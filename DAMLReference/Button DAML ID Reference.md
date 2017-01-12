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
<li><a href="#catalog">Catalog</a></li>
<li><a href="#core">Core</a></li>
<li><a href="#datareviewer">DataReviewer</a></li>
<li><a href="#editing">Editing</a></li>
<li><a href="#geoprocessing">GeoProcessing</a></li>
<li><a href="#layouts">Layouts</a></li>
<li><a href="#mapping">Mapping</a></li>
<li><a href="#taskassistant">TaskAssistant</a></li>
<li><a href="#workflow">Workflow</a></li>
</ul>

<br><h4><a id="catalog">Catalog</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Compress<br><i>esri_CompressFileGdbButton</i> 
                    <br>Compresses the data on the selected item
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Compress<br><i>esri_CompressFileGdbItemButton</i> 
                    <br>Compresses the data on the selected item
                    <br>Condition: <i>esri_projectItem_SelectedItemIsNotCompressedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_DatabasePropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_DatabasePropertiesButton</i> 
                    <br>View enteprise geodatabase connection properties; on enterprise database context menu
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Disable Archiving<br><i>esri_DisableArchivingButton</i> 
                    <br>Disables archiving on the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsArchiveEnabledCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Disable Editor Tracking<br><i>esri_DisableEditorTrackingButton</i> 
                    <br>Disables editor tracking on the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_DomainsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td>
<td>Domains<br><i>esri_DomainsViewButton</i> 
                    <br>Open Domains view for the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_openDomainsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_EGDBRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_EGDBRemoveButton</i> 
                    <br>Delete a database connection file; on context menu for all database connections
                    <br>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Enable Archiving<br><i>esri_EnableArchivingButton</i> 
                    <br>Enables archiving on the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Enable Editor Tracking<br><i>esri_EnableEditorTrackingButton</i> 
                    <br>Enables editor tracking on the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_FGDBDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_FGDBDeleteButton</i> 
                    <br>Delete a file geodatabase; on context menu for all file geodatabases
                    <br>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_FieldsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td>
<td>Fields<br><i>esri_FieldsViewButton</i> 
                    <br>Open Fields view for the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_FileGDBPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_FileGDBPropertiesButton</i> 
                    <br>View file geodatabase connection properties; on database context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_folderConnectionAddButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd16.png"></span></td>
<td>Add Folder Connection<br><i>esri_folderConnectionAddButton</i> 
                    <br>Add a new folder connection to the project; on Folders context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_folderConnectionMakeDefaultButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br><i>esri_folderConnectionMakeDefaultButton</i> 
                    <br>Set the selected folder connection as the project's home folder; on folder connection context menu
                    <br>Condition: <i>esri_projectItem_DefaultFolderSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_folderConnectionRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_folderConnectionRemoveButton</i> 
                    <br>Remove a folder connection from the project; on folder connection context menu
                    <br>Condition: <i>esri_projectItem_DefaultFolderSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBAlterDiagramTemplate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Alter Diagram Template<br><i>esri_GDBAlterDiagramTemplate</i> 
                    <br>Alter a diagram template; on diagram dataset context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_GDBCopy"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_GDBCopy</i> 
                    <br>Copy the selected geodatabase item to the clipboard; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateAddressLocatorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Locator<br><i>esri_GDBCreateAddressLocatorButton</i> 
                    <br>Create a new locator in a geodatabase; not currently included in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateCompositeAddressLocatorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Composite Locator<br><i>esri_GDBCreateCompositeAddressLocatorButton</i> 
                    <br>Create a new locator in a geodatabase; not currently included in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateDatabaseViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassEmpty16.png"></span></td>
<td>View<br><i>esri_GDBCreateDatabaseViewButton</i> 
                    <br>Create a new view in a geodatabase; in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateFeatureClassButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassPolygon16.png"></span></td>
<td>Feature Class<br><i>esri_GDBCreateFeatureClassButton</i> 
                    <br>Create a new feature class in a geodatabase; in New context menu for geodatabases and feature datasets
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateFeatureDatasetButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureDataset16.png"></span></td>
<td>Feature Dataset<br><i>esri_GDBCreateFeatureDatasetButton</i> 
                    <br>Create a new feature dataset in a geodatabase; in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateMosaicDatasetButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseMosaicDataset16.png"></span></td>
<td>Mosaic Dataset<br><i>esri_GDBCreateMosaicDatasetButton</i> 
                    <br>Create a new mosaic dataset in a geodatabase; in New context menu for geodatabases
                    <br>Condition: <i>esri_license_HasStandardLicenseAndNotNonGDBItemCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateNewPythonToolboxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td>
<td>Python Toolbox<br><i>esri_GDBCreateNewPythonToolboxButton</i> 
                    <br>New Python Toolbox.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateNewToolboxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>Toolbox<br><i>esri_GDBCreateNewToolboxButton</i> 
                    <br>New Toolbox.
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateRasterDatasetButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRasterGrid16.png"></span></td>
<td>Raster Dataset<br><i>esri_GDBCreateRasterDatasetButton</i> 
                    <br>Create a raster dataset in a geodatabase; in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateRelationshipClassButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationship16.png"></span></td>
<td>Relationship<br><i>esri_GDBCreateRelationshipClassButton</i> 
                    <br>Create a new relationship in a geodatabase; in New context menu for geodatabases and feature datasets
                    <br>Condition: <i>esri_license_HasStandardLicenseAndNotNonGDBItemCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBCreateTableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTable16.png"></span></td>
<td>Table<br><i>esri_GDBCreateTableButton</i> 
                    <br>Create a new table in a geodatabase; in New context menu for geodatabases
                    <br>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBDatabaseConnectionPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Connection Properties<br><i>esri_GDBDatabaseConnectionPropertiesButton</i> 
                    <br>View enteprise database connection credentials; on enterprise database context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_GDBDeleteDiagramTemplate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete Diagram Template<br><i>esri_GDBDeleteDiagramTemplate</i> 
                    <br>Delete a diagram template; on diagram dataset context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_GDBGeoDatabaseConnectionPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseProperties16.png"></span></td>
<td>Geodatabase Connection Properties<br><i>esri_GDBGeoDatabaseConnectionPropertiesButton</i> 
                    <br>View enteprise geodatabase connection properties; on enterprise database context menu
                    <br>Condition: <i>esri_projectItem_geoDatabaseConnectionCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBMakeDefaultButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br><i>esri_GDBMakeDefaultButton</i> 
                    <br>Set the selected geodatabase as the project's default geodatabase; on geodatabase context menu
                    <br>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBNewDiagramTemplate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Diagram Template<br><i>esri_GDBNewDiagramTemplate</i> 
                    <br>Add a new diagram template; on diagram dataset context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToDatabase"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br><i>esri_GDBPasteSpecialToDatabase</i> 
                    <br>Paste the item on the clipboard to a geodatabase; on context menu
                    <br>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToFeatureDataset"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br><i>esri_GDBPasteSpecialToFeatureDataset</i> 
                    <br>Paste the item on the clipboard to a feature dataset; on context menu
                    <br>Condition: <i>esri_project_canPasteToFeatureDatasetCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToWorkspace"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br><i>esri_GDBPasteSpecialToWorkspace</i> 
                    <br>Paste the geodatabase on the clipboard to a workspace; on context menu
                    <br>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteToDatabase"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_GDBPasteToDatabase</i> 
                    <br>Paste the item on the clipboard to a geodatabase; on context menu
                    <br>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteToFeatureDataset"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_GDBPasteToFeatureDataset</i> 
                    <br>Paste the item on the clipboard to a feature dataset; on context menu
                    <br>Condition: <i>esri_project_canPasteToFeatureDatasetCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteToFolder"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_GDBPasteToFolder</i> 
                    <br>Paste the geodatabase on the clipboard to a folder; on context menu
                    <br>Condition: <i>esri_project_canPasteToFolderCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBPasteToWorkspace"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_GDBPasteToWorkspace</i> 
                    <br>Paste the geodatabase on the clipboard to a workspace; on context menu
                    <br>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_GDBRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_GDBRemoveButton</i> 
                    <br>Remove a geodatabase from the project; on geodatabase context menus
                    <br>Condition: <i>esri_projectItem_DefaultGDBIsNotSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_addFolderConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td>
<td>Add Folder<br><i>esri_geodatabase_addFolderConnectionButton</i> 
                    <br>Add a new folder connection to the project; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_addLocatorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocatorAdd32.png"></span></td>
<td>Add Locator<br><i>esri_geodatabase_addLocatorButton</i> 
                    <br>Add an existing locator to the project; on ribbon and Locators context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_databaseConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>New Database Connection<br><i>esri_geodatabase_databaseConnectionButton</i> 
                    <br>Create a new database connection; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_databaseConnectionButton_contextMenu"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>New Database Connection<br><i>esri_geodatabase_databaseConnectionButton_contextMenu</i> 
                    <br>Create a new database connection; on Databases context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_existingGeoDatabaseButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Add Database<br><i>esri_geodatabase_existingGeoDatabaseButton</i> 
                    <br>Add an existing file geodatabase or database connection to the project; on ribbon and Databases context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br><i>esri_geodatabase_newGeoDatabaseButton</i> 
                    <br>Create a new file geodatabase; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton_contextMenu"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br><i>esri_geodatabase_newGeoDatabaseButton_contextMenu</i> 
                    <br>Create a new file geodatabase; on Databases context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Open tool<br><i>esri_geoprocessing_openSubTool</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_itemInfoAddPackageToProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br><i>esri_itemInfoAddPackageToProjectButton</i> 
                    <br>Add locator package to the project; on locator package context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_itemInfoAddToProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br><i>esri_itemInfoAddToProjectButton</i> 
                    <br>Add a locator to the project; on locator and geocoding service context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_itemInfoRefreshButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Refresh<br><i>esri_itemInfoRefreshButton</i> 
                    <br>Refresh the selected container in the Project pane; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_layoutItemPAGXImportOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br><i>esri_layoutItemPAGXImportOpenButton</i> 
                    <br>Add a Pro layout to the project; on layout file context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_locatorsConnectionRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_locatorsConnectionRemoveButton</i> 
                    <br>Remove a locator from the project; on locator context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapItemMAPXImportOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br><i>esri_mapItemMAPXImportOpenButton</i> 
                    <br>Add a Pro map to the project; on map file context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapItemMxdImportOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Import And Open<br><i>esri_mapItemMxdImportOpenButton</i> 
                    <br>Import a map, globe, or scene document to the project; on document context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_AddOnlineStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br><i>esri_mapping_AddOnlineStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_AGSUserConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISAdd32.png"></span></td>
<td>New ArcGIS Server<br><i>esri_mapping_AGSUserConnectionButton</i> 
                    <br>Create a new ArcGIS Server connection and add it to the project; on ribbon.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_compositeLocatorProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br><i>esri_mapping_compositeLocatorProperties</i> 
                    <br>Add a locator to the project; on locator and geocoding service context menu
                    <br>Condition: <i>esri_license_HasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_LocatorProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br><i>esri_mapping_LocatorProperties</i> 
                    <br>Add a locator to the project; on locator and geocoding service context menu
                    <br>Condition: <i>esri_license_HasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_portalLocatorProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br><i>esri_mapping_portalLocatorProperties</i> 
                    <br>Add a locator to the project; on locator and geocoding service context menu
                    <br>Condition: <i>esri_geodatabase_dummyConditionWhichIsAlwaysFalse</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_serverLocatorProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br><i>esri_mapping_serverLocatorProperties</i> 
                    <br>Add a locator to the project; on locator and geocoding service context menu
                    <br>Condition: <i>esri_geodatabase_dummyConditionWhichIsAlwaysFalse</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_WCSConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>New WCS Server<br><i>esri_mapping_WCSConnectionButton</i> 
                    <br>Create a new OGC WCS connection and add it to the project; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_WMSConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>New WMS Server<br><i>esri_mapping_WMSConnectionButton</i> 
                    <br>Create a new OGC WMS connection and add it to the project; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_WMTSConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>New WMTS Server<br><i>esri_mapping_WMTSConnectionButton</i> 
                    <br>Create a new OGC WMTS connection and add it to the project; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_onlineItemAddToActiveMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Current Map<br><i>esri_onlineItemAddToActiveMapButton</i> 
                    <br>Add the selected portal item to a the active map; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_onlineItemDelete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete<br><i>esri_onlineItemDelete</i> 
                    <br>Delete the selected item from the active portal; on context menu
                    <br>Condition: <i>esri_core_projectitem_can_delete</i></td > 
</tr>
<tr>
<td><span title="esri_packageItemUnpackOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br><i>esri_packageItemUnpackOpenButton</i> 
                    <br>Add a packaged map to the project; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectGDBItemDelete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_projectGDBItemDelete</i> 
                    <br>Delete the selected geodatabase item; on geodatabase item context menus
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddAGSUserConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISAdd16.png"></span></td>
<td>New ArcGIS Server Connection<br><i>esri_projectItemAddAGSUserConnection</i> 
                    <br>Create a new ArcGIS Server connection and add it to the project; on Servers context menu.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddAsGroundElevation"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add As Ground Elevation<br><i>esri_projectItemAddAsGroundElevation</i> 
                    <br>Add the selected item as ground elevation; on context menu
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddToActiveMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Current Map<br><i>esri_projectItemAddToActiveMapButton</i> 
                    <br>Add the selected item to the active map; on context menu
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddToNewDiagramMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OpenDiagView32.png"></span></td>
<td>Add To New Diagram Map<br><i>esri_projectItemAddToNewDiagramMapButton</i> 
                    <br>Add the selected item to a new diagram map; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddToNewMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To New Map<br><i>esri_projectItemAddToNewMapButton</i> 
                    <br>Add the selected item to a new map; on context menu
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddToNewSceneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To New Scene<br><i>esri_projectItemAddToNewSceneButton</i> 
                    <br>Add the selected item to a new scene; on context menu
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddToProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add To Project<br><i>esri_projectItemAddToProjectButton</i> 
                    <br>Add a server or database to the project; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddWCSConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSAdd16.png"></span></td>
<td>New WCS Server Connection<br><i>esri_projectItemAddWCSConnection</i> 
                    <br>Create a new WCS Server connection and add it to the project; on Servers context menu.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddWMSConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td>
<td>New WMS Server Connection<br><i>esri_projectItemAddWMSConnection</i> 
                    <br>Create a new WMS Server connection and add it to the project; on Servers context menu.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemAddWMTSConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd16.png"></span></td>
<td>New WMTS Server Connection<br><i>esri_projectItemAddWMTSConnection</i> 
                    <br>Create a new WMTS Server connection and add it to the project; on Servers context menu.
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemDelete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_projectItemDelete</i> 
                    <br>Delete the selected item; on item context menus
                    <br>Condition: <i>esri_mapping_openProjectState</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_projectItemPropertiesButton</i> 
                    <br>Shows the properties of the project item
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemServerConnectionRefreshItemAsync"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Refresh<br><i>esri_projectItemServerConnectionRefreshItemAsync</i> 
                    <br>Refresh the selected server connection in the Project pane; on server connection context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemServerConnectionRemove"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_projectItemServerConnectionRemove</i> 
                    <br>Remove a server connection from the project; on server connection context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_projectItemViewDescription"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td>
<td>View Metadata<br><i>esri_projectItemViewDescription</i> 
                    <br>View metadata for the selected item; on context menu
                    <br>Condition: <i>esri_view_metadata_contextmenuCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Register As Versioned...<br><i>esri_RegisterAsVersionedButton</i> 
                    <br>Registers the selected enterprise geodatabase item as versioned; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsNotVersionedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Register with Geodatabase<br><i>esri_RegisterWithGdbButton</i> 
                    <br>Registers the selected item with the geodatabase; on context menu
                    <br>Condition: <i>esri_projectItem_isNotRegisteredWithGDBCondition</i></td > 
</tr>
<tr>
<td><span title="esri_SqlitePropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_SqlitePropertiesButton</i> 
                    <br>View SQLite geodatabase connection properties; on enterprise database context menu
                    <br>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_SubtypesViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView16.png"></span></td>
<td>Subtypes<br><i>esri_SubtypesViewButton</i> 
                    <br>Open Subtypes view for the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_openSubtypesCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Uncompress<br><i>esri_UncompressFileGdbButton</i> 
                    <br>Uncompresses the data on the selected item
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Uncompress<br><i>esri_UncompressFileGdbItemButton</i> 
                    <br>Uncompresses the data on the selected item
                    <br>Condition: <i>esri_projectItem_SelectedItemIsCompressedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Unregister As Versioned<br><i>esri_UnregisterAsVersionedButton</i> 
                    <br>Unregisters the selected enterprise geodatabase item as versioned; on context menu
                    <br>Condition: <i>esri_projectItem_SelectedItemIsVersionedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_VersionsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td>
<td>Versions<br><i>esri_VersionsViewButton</i> 
                    <br>Open Versions view for the selected geodatabase item; on context menu
                    <br>Condition: <i>esri_projectItem_openVersionsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_webMapItemAddToProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br><i>esri_webMapItemAddToProjectButton</i> 
                    <br>Add a web map or web scene to the project; on context menu
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_WorkspaceDomainsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td>
<td>Domains<br><i>esri_WorkspaceDomainsViewButton</i> 
                    <br>Open Domains view for the selected workspace item; on context menu
                    <br>Condition: <i>esri_projectItem_openDomainsCondition</i></td > 
</tr>
</table>
<h4><a id="core">Core</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_core_editCopyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy<br><i>esri_core_editCopyButton</i> 
                    <br>Copy the selected item to the clipboard; on ribbon
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_editCutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td>
<td>Cut<br><i>esri_core_editCutButton</i> 
                    <br>Cut the selected item and place the item on the clipboard; on ribbon
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_editDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete<br><i>esri_core_editDeleteButton</i> 
                    <br>Delete the selection; on map editing context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_editPasteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_core_editPasteButton</i> 
                    <br>Paste the item on the clipboard; on ribbon and Project pane default context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_editPasteSpecialButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste Special<br><i>esri_core_editPasteSpecialButton</i> 
                    <br>Paste the item on the clipboard using special settings; on ribbon
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_exitApplicationButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Close16.png"></span></td>
<td>Exit<br><i>esri_core_exitApplicationButton</i> 
                    <br>Stop ArcGIS Pro; on the Project tab
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_newProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectNew16.png"></span></td>
<td>New<br><i>esri_core_newProjectButton</i> 
                    <br>Create a new project; on quick access toolbar
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_openProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState32.png"></span></td>
<td>Open<br><i>esri_core_openProjectButton</i> 
                    <br>Open an existing project; on quick access toolbar
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewCaptureThumbnail"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create Thumbnail<br><i>esri_core_previewCaptureThumbnail</i> 
                    
                    <br>Condition: <i>esri_core_previewCaptureThumbnail_condition</i></td > 
</tr>
<tr>
<td><span title="esri_core_previewFixedZoomInButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Fixed Zoom In<br><i>esri_core_previewFixedZoomInButton</i> 
                    <br>Fixed zoom in
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewFixedZoomOutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Fixed Zoom Out<br><i>esri_core_previewFixedZoomOutButton</i> 
                    <br>Fixed zoom out
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewNextExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next Extent<br><i>esri_core_previewNextExtentButton</i> 
                    <br>Next extent
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewPrevExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous Extent<br><i>esri_core_previewPrevExtentButton</i> 
                    <br>Previous extent
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewZoomFullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td>
<td>Zoom Full Extent<br><i>esri_core_previewZoomFullButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_previewZoomToSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td>
<td>Zoom To Selection<br><i>esri_core_previewZoomToSelectionButton</i> 
                    <br>Zoom to selected features
                    <br>Condition: <i>esri_core_previewZoomToSelectionButton</i></td > 
</tr>
<tr>
<td><span title="esri_core_redoButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td>
<td>Redo<br><i>esri_core_redoButton</i> 
                    <br>Redo the previous operation; on quick access toolbar
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_rename"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil16.png"></span></td>
<td>Rename<br><i>esri_core_rename</i> 
                    <br>Rename the selected item; on context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_saveProjectAsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSaveAs32.png"></span></td>
<td>Save As<br><i>esri_core_saveProjectAsButton</i> 
                    <br>Save the current project to a new file; on Project tab
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_core_saveProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSave32.png"></span></td>
<td>Save<br><i>esri_core_saveProjectButton</i> 
                    <br>Save changes to the current project; on Project tab
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_core_showContentsDockPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowShow32.png"></span></td>
<td>Contents<br><i>esri_core_showContentsDockPane</i> 
                    <br>Show the Contents pane; on ribbon
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Help<br><i>esri_core_showHelpButton</i> 
                    <br>Show the Help system; on the Project tab
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_showOptionsSheetButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Options<br><i>esri_core_showOptionsSheetButton</i> 
                    <br>Show the Options dialog; on the Project tab
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_showProjectDockPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td>
<td>Project Pane<br><i>esri_core_showProjectDockPane</i> 
                    <br>Show the Project pane; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_core_showProjectView"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject32.png"></span></td>
<td>Project View<br><i>esri_core_showProjectView</i> 
                    <br>Show the Project view; on ribbon
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_core_syncPortalItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Sync<br><i>esri_core_syncPortalItemButton</i> 
                    <br>Delete the copy of the item in the project and re-add the original portal item; on map context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_undoButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Undo<br><i>esri_core_undoButton</i> 
                    <br>Undo the previous operation; on quick access toolbar
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_core_unlinkPortalItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOverlayLinked16.png"></span></td>
<td>Unlink<br><i>esri_core_unlinkPortalItemButton</i> 
                    
                    <i></i></td > 
</tr>
</table>
<h4><a id="datareviewer">DataReviewer</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_dataReviewer_ActivateUpdateResultsPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerUpdateResults16.png"></span></td>
<td>Update Results<br><i>esri_dataReviewer_ActivateUpdateResultsPane</i> 
                    <br>Open Update Results pane with selected results from Reviewer Results pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_addBatchJobsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerBatchChecksAdd32.png"></span></td>
<td>Add Reviewer Batch Jobs<br><i>esri_dataReviewer_addBatchJobsButton</i> 
                    <br>Add Reviewer Batch Jobs to Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_addReviewerConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResourcesAdd32.png"></span></td>
<td>Add Reviewer Results<br><i>esri_dataReviewer_addReviewerConnectionButton</i> 
                    <br>Add Reviewer Results to Project
                    <br>Condition: <i>esri_datareviewer_reviewerWorkspaceCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJob_currentMapExtent"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksActivMap16.png"></span></td>
<td>Active Map Extent<br><i>esri_dataReviewer_batchJob_currentMapExtent</i> 
                    <br>Executes Reviewer Batch Job on Active Map Extent
                    <br>Condition: <i>esri_dataReviewer_executeBatchJobCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJob_fullDatabase"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksFullDatabase32.png"></span></td>
<td>Full Database<br><i>esri_dataReviewer_batchJob_fullDatabase</i> 
                    <br>Executes Reviewer Batch Job on Full Database
                    <br>Condition: <i>esri_dataReviewer_executeBatchJobCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_BatchJob_Remove"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_dataReviewer_BatchJob_Remove</i> 
                    <br>Remove Reviewer Batch Job from Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJobAddToProjectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Project<br><i>esri_dataReviewer_batchJobAddToProjectButton</i> 
                    <br>Add Reviewer Batch Job to Project from Folder
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_CloseManageQuality"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericError32.png"></span></td>
<td>Close Manage Quality<br><i>esri_dataReviewer_CloseManageQuality</i> 
                    <br>Close Manage Quality tab
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_DeleteReviewerRules"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br><i>esri_dataReviewer_DeleteReviewerRules</i> 
                    <br>Delete selected Reviewer rules
                    <br>Condition: <i>esri_dataReviewer_deleteRuleCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ImportRules"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerImportRules32.png"></span></td>
<td>Import...<br><i>esri_dataReviewer_ImportRules</i> 
                    <br>TBD
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ManageQuality"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerLifecycleVerified32.png"></span></td>
<td>Manage Quality<br><i>esri_dataReviewer_ManageQuality</i> 
                    <br>Manage the quality of the data
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_OpenMetadataSelectedItems"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td>
<td>Open<br><i>esri_dataReviewer_OpenMetadataSelectedItems</i> 
                    <br>Open metadata of the Reviewer Results from Reviewer Results pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_OpenRulesViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerReviewerRule32.png"></span></td>
<td>Reviewer Rules<br><i>esri_dataReviewer_OpenRulesViewButton</i> 
                    <br>Open Reviewer rules view for the selected layer
                    <br>Condition: <i>esri_dataReviewer_RelevantLayersCondition</i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_PanToSelectedItems"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanToSelectedItems16.png"></span></td>
<td>Pan To Results<br><i>esri_dataReviewer_PanToSelectedItems</i> 
                    <br>Pan to Reviewer Results from Reviewer Results pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_AddSession"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Session...<br><i>esri_dataReviewer_ReviewResults_AddSession</i> 
                    <br>Add Reviewer Sessions to Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_NewSession"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerSessionNew32.png"></span></td>
<td>New Session...<br><i>esri_dataReviewer_ReviewResults_NewSession</i> 
                    <br>Create a new Reviewer Session to Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_RemoveConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove Results Connection<br><i>esri_dataReviewer_ReviewResults_RemoveConnection</i> 
                    <br>Remove Reviewer Results from Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_UpdateConnection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerConnection16.png"></span></td>
<td>Update Results Connection...<br><i>esri_dataReviewer_ReviewResults_UpdateConnection</i> 
                    <br>Update connection to Reviewer Results in Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_DeleteSession"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete...<br><i>esri_dataReviewer_Session_DeleteSession</i> 
                    <br>Delete Reviewer Session from Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_MakeDefault"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br><i>esri_dataReviewer_Session_MakeDefault</i> 
                    <br>Set the selected Session as default
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_OpenResults"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResultsShow16.png"></span></td>
<td>Open<br><i>esri_dataReviewer_Session_OpenResults</i> 
                    <br>Open Reviewer Results pane with results from the Session
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_RemoveSession"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_dataReviewer_Session_RemoveSession</i> 
                    <br>Remove Reviewer Session from Project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_dataReviewer_ZoomToSelectedItems"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToSelectedItems16.png"></span></td>
<td>Zoom To Results<br><i>esri_dataReviewer_ZoomToSelectedItems</i> 
                    <br>Zoom to Reviewer Results from Reviewer Results pane
                    <i></i></td > 
</tr>
</table>
<h4><a id="editing">Editing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_editing_AbsoluteXYZContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td>
<td>Absolute X,Y,Z...<br><i>esri_editing_AbsoluteXYZContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add to Favorites<br><i>esri_editing_addFavoriteCommand</i> 
                    <br>Add command to favorites in Modify Features pane.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add to Tools Gallery<br><i>esri_editing_addGalleryCommand</i> 
                    <br>Add command to edit tools gallery.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_addToFeatureClass"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td>
<td>Add To Feature Class<br><i>esri_editing_addToFeatureClass</i> 
                    
                    <br>Condition: <i>esri_editing_PointTemplate_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_AlignEdgeCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignEdge32.png"></span></td>
<td>Align Edge<br><i>esri_editing_AlignEdgeCommand</i> 
                    <br>Align topological edges.
                    <br>Condition: <i>esri_editing_TopologyCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_AlignFeaturesCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignToShape32.png"></span></td>
<td>Align Features<br><i>esri_editing_AlignFeaturesCommand</i> 
                    <br>Align features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_AngleCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>Angle...<br><i>esri_editing_AngleCommand</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ArcConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingArcConstructor32.png"></span></td>
<td>Arc Segment<br><i>esri_editing_ArcConstructor</i> 
                    <br>Sketch line segment as an arc on the map.
                    <br>Condition: <i>esri_editing_LineSketch_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddNewToRelationshipContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationshipSelect32.png"></span></td>
<td>Add New To Relationship<br><i>esri_editing_Attributes_AddNewToRelationshipContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectRelatedRecords32.png"></span></td>
<td>Add Selected To Relationship<br><i>esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddToMapContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Map<br><i>esri_editing_Attributes_AddToMapContextMenuItem</i> 
                    <br>Add related layer or table to map (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_ClearSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear Selection<br><i>esri_editing_Attributes_ClearSelectionContextMenuItem</i> 
                    <br>Clear selected features (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_CopyAttributesContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy Attributes<br><i>esri_editing_Attributes_CopyAttributesContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_DeleteSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br><i>esri_editing_Attributes_DeleteSelectionContextMenuItem</i> 
                    <br>Delete selected items (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_FlashSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br><i>esri_editing_Attributes_FlashSelectionContextMenuItem</i> 
                    <br>Flash selected features (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_LayerPropertiesContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Layer Properties<br><i>esri_editing_Attributes_LayerPropertiesContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplateFromFeature32.png"></span></td>
<td>New Template From Feature<br><i>esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_OnlySelectThisContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect32.png"></span></td>
<td>Only Select This<br><i>esri_editing_Attributes_OnlySelectThisContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_OpenTableContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Attribute Table<br><i>esri_editing_Attributes_OpenTableContextMenuItem</i> 
                    <br>Open Attribute Table (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_OpenTableWithSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Attribute Table Showing Selection<br><i>esri_editing_Attributes_OpenTableWithSelectionContextMenuItem</i> 
                    <br>Open Attribute Table showing selection (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_PanToSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected16.png"></span></td>
<td>Pan To<br><i>esri_editing_Attributes_PanToSelectionContextMenuItem</i> 
                    <br>Pan to selected features (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_PasteAttributesContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste Attributes<br><i>esri_editing_Attributes_PasteAttributesContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td>
<td>Remove All From Relationship<br><i>esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_RemoveFromRelationshipContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td>
<td>Remove From Relationship<br><i>esri_editing_Attributes_RemoveFromRelationshipContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_SelectContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Select<br><i>esri_editing_Attributes_SelectContextMenuItem</i> 
                    <br>Select feature (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Standalone Table Properties<br><i>esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_UnselectContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Unselect<br><i>esri_editing_Attributes_UnselectContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Attributes_ZoomToSelectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td>
<td>Zoom To<br><i>esri_editing_Attributes_ZoomToSelectionContextMenuItem</i> 
                    <br>Zoom to selected features (Attribute pane context menu item).
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_BezierConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBezierCurveConstructor32.png"></span></td>
<td>Bezier Curve Segment<br><i>esri_editing_BezierConstructor</i> 
                    <br>Sketch line segment as a Bezier curve on the map.
                    <br>Condition: <i>esri_editing_LineSketch_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_BufferFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBuffer32.png"></span></td>
<td>Buffer<br><i>esri_editing_BufferFeatures</i> 
                    <br>Creates buffer polygons around input features to a specified distance.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>To Bezier Curve<br><i>esri_editing_changesegment_ToBezierCurveCommand</i> 
                    <br>Change line segment to be Bezier curve.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>To Circular Arc<br><i>esri_editing_changesegment_ToCircularArcCommand</i> 
                    <br>Change line segment to be circular.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>To Line<br><i>esri_editing_changesegment_ToLineCommand</i> 
                    <br>Change line segment to be straight.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ClearSketch"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchDiscard32.png"></span></td>
<td>Cancel<br><i>esri_editing_ClearSketch</i> 
                    <br>Discard sketch changes and exit operation.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ClipCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures32.png"></span></td>
<td>Clip<br><i>esri_editing_ClipCommand</i> 
                    <br>Clip features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ConstructPointsAlongLineCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructPoints32.png"></span></td>
<td>Create Points Along Line<br><i>esri_editing_ConstructPointsAlongLineCommand</i> 
                    <br>Create points along an existing line.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ContinueFeature"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td>
<td>Continue Feature<br><i>esri_editing_ContinueFeature</i> 
                    <br>Continue sketching a feature.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_CreateAllTemplates"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplatesForLayer16.png"></span></td>
<td>Create all templates<br><i>esri_editing_CreateAllTemplates</i> 
                    <br>Create new feature templates.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DeflectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeflectionConstructor32.png"></span></td>
<td>Deflection...<br><i>esri_editing_DeflectionContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DeleteAllTemplates"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete all templates<br><i>esri_editing_DeleteAllTemplates</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DeleteVertexContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete Vertex<br><i>esri_editing_DeleteVertexContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DelSelFeaturesBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br><i>esri_editing_DelSelFeaturesBtn</i> 
                    <br>Delete selected features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_DeltaXYZContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td>
<td>Delta X,Y,Z...<br><i>esri_editing_DeltaXYZContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DirectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionConstructor32.png"></span></td>
<td>Direction...<br><i>esri_editing_DirectionContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DirectionDistanceContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceDirectionConstructor32.png"></span></td>
<td>Direction/Distance...<br><i>esri_editing_DirectionDistanceContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DiscardEditsBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDiscardEdits32.png"></span></td>
<td>Discard<br><i>esri_editing_DiscardEditsBtn</i> 
                    <br>Discard edits.
                    <br>Condition: <i>esri_editing_HasEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_DistanceContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceConstructor32.png"></span></td>
<td>Distance...<br><i>esri_editing_DistanceContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_DuplicateVerticalCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td>
<td>Duplicate Vertical<br><i>esri_editing_DuplicateVerticalCommand</i> 
                    <br>Duplicate Z-aware features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_DuplicateVerticalContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td>
<td>Duplicate Vertical<br><i>esri_editing_DuplicateVerticalContextMenuItem</i> 
                    <br>Duplicate Z-aware features (map context menu item).
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesAdd"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td>
<td>Add<br><i>esri_editing_EditVerticesAdd</i> 
                    <br>Add vertices to feature in edit vertices mode.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesContinue"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td>
<td>Continue Feature<br><i>esri_editing_EditVerticesContinue</i> 
                    <br>Continue sketching a feature in edit vertices mode.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesDelete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td>
<td>Delete<br><i>esri_editing_EditVerticesDelete</i> 
                    <br>Delete vertices from feature in edit vertices mode.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesModifyFeature"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td>
<td>Vertices<br><i>esri_editing_EditVerticesModifyFeature</i> 
                    <br>Edit feature vertices.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesMove"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td>
<td>Move<br><i>esri_editing_EditVerticesMove</i> 
                    <br>Move selected features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesNormal"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td>
<td>Normal<br><i>esri_editing_EditVerticesNormal</i> 
                    <br>Select vertices of feature in edit vertices mode.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesRotate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td>
<td>Rotate<br><i>esri_editing_EditVerticesRotate</i> 
                    <br>Rotate selected features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EditVerticesScale"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td>
<td>Scale<br><i>esri_editing_EditVerticesScale</i> 
                    <br>Scale selected features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_EndPointArcConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMidpointArcSegmentTool32.png"></span></td>
<td>End Point Arc Segment<br><i>esri_editing_EndPointArcConstructor</i> 
                    <br>Sketch line segment as an end of arc on the map.
                    <br>Condition: <i>esri_editing_LineSketch_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorClearSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td>
<td>Clear<br><i>esri_editing_errorInspectorClearSelectionButton</i> 
                    <br>Clear selected error rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorFlashButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br><i>esri_editing_errorInspectorFlashButton</i> 
                    <br>Flash in map the error feature in the current row within table
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMapExtentFilter"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent16.png"></span></td>
<td>Map Extent<br><i>esri_editing_errorInspectorMapExtentFilter</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMarkAsErrors"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td>
<td>Clear Exception<br><i>esri_editing_errorInspectorMarkAsErrors</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMarkAsExceptions"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td>
<td>Mark As Exception<br><i>esri_editing_errorInspectorMarkAsExceptions</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorPanToButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToRow16.png"></span></td>
<td>Pan To<br><i>esri_editing_errorInspectorPanToButton</i> 
                    <br>Pan to error feature in the current row within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorPopupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool16.png"></span></td>
<td>Pop-up<br><i>esri_editing_errorInspectorPopupButton</i> 
                    <br>Show pop-up for this row in the table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectAllButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br><i>esri_editing_errorInspectorSelectAllButton</i> 
                    <br>Select all error rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectErrorFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectTopologyFeatures16.png"></span></td>
<td>Features<br><i>esri_editing_errorInspectorSelectErrorFeatures</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectRowButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect16.png"></span></td>
<td>Select/Unselect<br><i>esri_editing_errorInspectorSelectRowButton</i> 
                    <br>Toggle selection of this row in the table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSwitchSelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Switch<br><i>esri_editing_errorInspectorSwitchSelButton</i> 
                    <br>Switch selected error rows within table.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Show Shape Length/Area<br><i>esri_editing_errorInspectorToggleShapeLengthArea</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorTopologyRuleFilter"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Filter16.png"></span></td>
<td>Rules<br><i>esri_editing_errorInspectorTopologyRuleFilter</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Topology Rule...<br><i>esri_editing_errorInspectorTopologyShowRuleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorValidateExtent"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent16.png"></span></td>
<td>Validate Extent<br><i>esri_editing_errorInspectorValidateExtent</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorZoomToButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoRow16.png"></span></td>
<td>Zoom To<br><i>esri_editing_errorInspectorZoomToButton</i> 
                    <br>Zoom to the error feature in the current row within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_errorInspectorZoomToSelectedButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td>
<td>Zoom To<br><i>esri_editing_errorInspectorZoomToSelectedButton</i> 
                    <br>Zoom map to selected errors within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ExplodeFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td>
<td>Explode<br><i>esri_editing_ExplodeFeatures</i> 
                    <br>Explode Features
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ExtendTrimFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExtendTrim32.png"></span></td>
<td>Extend or Trim<br><i>esri_editing_ExtendTrimFeatures</i> 
                    <br>Extends or Trims Line Features.
                    <br>Condition: <i>esri_editing_2DMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_FinishSketch"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td>
<td>Finish<br><i>esri_editing_FinishSketch</i> 
                    <br>Finish feature sketch.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_FinishSketchPart"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinishPart32.png"></span></td>
<td>Finish Part<br><i>esri_editing_FinishSketchPart</i> 
                    <br>Finish feature sketch part.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_GridCancel"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Cancel<br><i>esri_editing_GridCancel</i> 
                    
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_GridCommit"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Commit<br><i>esri_editing_GridCommit</i> 
                    
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_GridSetOriginAndRotationCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Editing_Background_Grid_Set_OriginRotation32.png"></span></td>
<td>Set Origin and Rotation<br><i>esri_editing_GridSetOriginAndRotationCommand</i> 
                    <br>Grid Set Origin and Rotation Command
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_GridSetOriginCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td>
<td>Set Origin<br><i>esri_editing_GridSetOriginCommand</i> 
                    <br>Grid Set Origin Command
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_GridSetRotationCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td>
<td>Set Rotation<br><i>esri_editing_GridSetRotationCommand</i> 
                    <br>Grid Set Rotation Command
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Group by function<br><i>esri_editing_groupByFunction</i> 
                    <br>Group edit commands and tools in Modify Features pane by function.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_HeightContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td>
<td>Height...<br><i>esri_editing_HeightContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_HeightGrabber"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingGetZFromView32.png"></span></td>
<td>Get Z From View<br><i>esri_editing_HeightGrabber</i> 
                    <br>Get elevation by clicking in a Scene view.
                    <br>Condition: <i>esri_editing_ElevationPickerEnabled</i></td > 
</tr>
<tr>
<td><span title="esri_editing_InsertVertexContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add Vertex<br><i>esri_editing_InsertVertexContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Large Icons<br><i>esri_editing_largeView</i> 
                    <br>Show edit commands and tools in Modify Feautres using large icons.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_LineConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineTool32.png"></span></td>
<td>Line<br><i>esri_editing_LineConstructor</i> 
                    <br>Sketch lines on the map.
                    <br>Condition: <i>esri_editing_LineSketch_condition</i></td > 
</tr>
<tr>
<td></td> 
<td>List<br><i>esri_editing_listView</i> 
                    <br>Show edit commands and tools in Modify Features pane as a list.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_MakeOnlyEditableLayerCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OnlyEditableLayer32.png"></span></td>
<td>Make this the only editable layer<br><i>esri_editing_MakeOnlyEditableLayerCommand</i> 
                    <br>Highlighted layer as only editable layer.
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Make Right...<br><i>esri_editing_MakeRightAngleContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_MergeFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td>
<td>Merge<br><i>esri_editing_MergeFeatures</i> 
                    <br>Merge features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_MoveContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td>
<td>Move...<br><i>esri_editing_MoveContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_MoveToContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td>
<td>Move To...<br><i>esri_editing_MoveToContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_MoveToFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTo32.png"></span></td>
<td>Move To<br><i>esri_editing_MoveToFeatures</i> 
                    <br>Move features
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_MpModelSelectorProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td>
<td>Properties<br><i>esri_editing_MpModelSelectorProperties</i> 
                    <br>Multipatch Model properties.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Set Editing Options<br><i>esri_editing_openEditingOptionsButton</i> 
                    <br>Set editing options.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Set Map Elevation Surface Properties<br><i>esri_editing_openMapSurfacesPropertiesButton</i> 
                    <br>Set map elevation surface properties.
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ParallelContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainParallel32.png"></span></td>
<td>Parallel<br><i>esri_editing_ParallelContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_PerpendicularContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainPerpendicular32.png"></span></td>
<td>Perpendicular<br><i>esri_editing_PerpendicularContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_PlanarizeLineFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPlanarize32.png"></span></td>
<td>Planarize<br><i>esri_editing_PlanarizeLineFeatures</i> 
                    <br>Planarize lines.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_RadiusContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRadius32.png"></span></td>
<td>Radius...<br><i>esri_editing_RadiusContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchAllAddresses"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>All Addresses<br><i>esri_editing_rematchAllAddresses</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchDefaultSortOrder"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td>
<td>Default Sort Order<br><i>esri_editing_rematchDefaultSortOrder</i> 
                    <br>Restore default sort for geocoded candidates - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchMapAllSuggestions"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric_B_32.png"></span></td>
<td>Map All Suggestions<br><i>esri_editing_rematchMapAllSuggestions</i> 
                    <br>Map all geocoded candidates - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryCustom"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Custom Query<br><i>esri_editing_rematchQueryCustom</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryMatchedTied"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Candidates Tied<br><i>esri_editing_rematchQueryMatchedTied</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryScoreAbove80"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Score 80 - 100<br><i>esri_editing_rematchQueryScoreAbove80</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryScoreBelow80"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Score below 80<br><i>esri_editing_rematchQueryScoreBelow80</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryUnmatched"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Unmatched Addresses<br><i>esri_editing_rematchQueryUnmatched</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_rematchQueryUnmatchedTied"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Unmatched Addresses with Candidates Tied<br><i>esri_editing_rematchQueryUnmatchedTied</i> 
                    <br>Rematch addresses filter - Context Menu Item
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Remove from Favorites<br><i>esri_editing_removeFavoriteCommand</i> 
                    <br>Remove command from favorites in Modify Features.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Remove from Tools Gallery<br><i>esri_editing_removeGalleryCommand</i> 
                    <br>Remove command from edit tools gallery.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ReplaceGeometry"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td>
<td>Replace Geometry<br><i>esri_editing_ReplaceGeometry</i> 
                    <br>Replace selected feature's geometry.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ReplaceMultiPatchContextCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceMultiPatch32.png"></span></td>
<td>Replace MultiPatch<br><i>esri_editing_ReplaceMultiPatchContextCommand</i> 
                    <br>Replace a multipatch.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ReshapeCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td>
<td>Reshape<br><i>esri_editing_ReshapeCommand</i> 
                    <br>Reshape features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Restart showing the constant elevation plane<br><i>esri_editing_RestartShowingConstantZPlane</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ReverseDirectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td>
<td>Reverse Direction<br><i>esri_editing_ReverseDirectionContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_SaveEditsBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br><i>esri_editing_SaveEditsBtn</i> 
                    <br>Save edits.
                    <br>Condition: <i>esri_editing_HasEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ScaleFactorCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>Scale...<br><i>esri_editing_ScaleFactorCommand</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_SegmentDeflectionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSegmentDeflectionConstructor32.png"></span></td>
<td>Segment Deflection...<br><i>esri_editing_SegmentDeflectionContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowAttributes"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td>
<td>Attributes<br><i>esri_editing_ShowAttributes</i> 
                    <br>Show Attributes pane.
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowCreateFeaturesBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td>
<td>Create<br><i>esri_editing_ShowCreateFeaturesBtn</i> 
                    <br>Show Create Features pane.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Editing<br><i>esri_editing_ShowEditablityTOC</i> 
                    <br>Show List by Editing view of Contents pane.
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowEditFeaturesBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td>
<td>Modify<br><i>esri_editing_ShowEditFeaturesBtn</i> 
                    <br>Show Modify Features pane.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>More Tools...<br><i>esri_editing_ShowEditFeaturesFromGallery</i> 
                    <br>Show Modify Features pane.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowErrorInspector"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td>
<td>Error Inspector<br><i>esri_editing_ShowErrorInspector</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowManageTemplatesBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOrganizeTemplates32.png"></span></td>
<td>Templates<br><i>esri_editing_ShowManageTemplatesBtn</i> 
                    <br>Show Manage Templates pane.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowStatusBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo32.png"></span></td>
<td>Status<br><i>esri_editing_ShowStatusBtn</i> 
                    <br>Show Editing Status dialog.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ShowTopologyErrorInspectorBtn"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td>
<td>Error Inspector<br><i>esri_editing_ShowTopologyErrorInspectorBtn</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Small Icons<br><i>esri_editing_smallView</i> 
                    <br>Show edit commands and tools in Modify Feautres using small icons.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_SplitFeatureCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td>
<td>Split<br><i>esri_editing_SplitFeatureCommand</i> 
                    <br>Split line and polygon features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_SplitLineCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitLineTool32.png"></span></td>
<td>Split Line<br><i>esri_editing_SplitLineCommand</i> 
                    <br>Split line features.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Split Segment<br><i>esri_editing_SplitSegmentContextMenuItem</i> 
                    <br>Finish feature sketch using square and finish.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_SquareAndFinishCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchSquareAndFinish32.png"></span></td>
<td>Square and Finish<br><i>esri_editing_SquareAndFinishCommand</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Start Grabbing Height From View<br><i>esri_editing_StartGrabbingCurrentZ</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Start Quick Selection mode<br><i>esri_editing_StartQuickSelection</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Stop Grabbing Height From View<br><i>esri_editing_StopGrabbingCurrentZ</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Start Quick Selection mode<br><i>esri_editing_StopQuickSelection</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Stop showing the constant elevation plane<br><i>esri_editing_StopShowingConstantZPlane</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_StretchTopology"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStretchProportional32.png"></span></td>
<td>Stretch Topology<br><i>esri_editing_StretchTopology</i> 
                    
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_extentFilterButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent32.png"></span></td>
<td>Extent<br><i>esri_editing_table_extentFilterButton</i> 
                    <br>Filter the table by extent.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_fieldsShowAliasButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td>
<td>Aliases<br><i>esri_editing_table_fieldsShowAliasButton</i> 
                    <br>Show field aliases for this table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_fieldsShowAllButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td>
<td>Show All<br><i>esri_editing_table_fieldsShowAllButton</i> 
                    <br>Show all fields for this table.
                    <br>Condition: <i>esri_editing_tablePane</i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_fieldsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td>
<td>Fields<br><i>esri_editing_table_fieldsViewButton</i> 
                    <br>Shows the fields view for the table in the active table view.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_openSelectedTablePaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Table From Selection<br><i>esri_editing_table_openSelectedTablePaneButton</i> 
                    <br>Open Attribute Table for a layer showing selection.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_openSelectedTablePaneMenuButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Attribute Table Showing Selection<br><i>esri_editing_table_openSelectedTablePaneMenuButton</i> 
                    <br>Open Attribute Table showing selection for a layer.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_openStandaloneTablePaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Open<br><i>esri_editing_table_openStandaloneTablePaneButton</i> 
                    <br>Open standalone Table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_openTablePaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Attribute Table<br><i>esri_editing_table_openTablePaneButton</i> 
                    <br>Open Attribute Table for a layer.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_rangeFilterButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td>
<td>Range<br><i>esri_editing_table_rangeFilterButton</i> 
                    <br>Filter the table by range.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_tableAddFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td>
<td>Add<br><i>esri_editing_table_tableAddFieldButton</i> 
                    <br>Add a new field in this table.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Clear Sort<br><i>esri_editing_table_tableClearSortButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Copy Selected Rows<br><i>esri_editing_table_tableCopySelectedRowsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Custom Sort<br><i>esri_editing_table_tableCustomSortButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_table_timeFilterButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime16.png"></span></td>
<td>Time<br><i>esri_editing_table_timeFilterButton</i> 
                    <br>Filter the table by time.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableCalculateFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td>
<td>Calculate Field<br><i>esri_editing_tableCalculateFieldButton</i> 
                    <br>Calculate field values within a table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableClearSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableClearSelection16.png"></span></td>
<td>Clear<br><i>esri_editing_tableClearSelectionButton</i> 
                    <br>Clear selected rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableDeleteFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td>
<td>Delete<br><i>esri_editing_tableDeleteFieldButton</i> 
                    <br>Delete a field from a table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableDeleteRow"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete Row<br><i>esri_editing_tableDeleteRow</i> 
                    <br>Delete this row in the table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableDeleteSelected"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteSelection32.png"></span></td>
<td>Delete<br><i>esri_editing_tableDeleteSelected</i> 
                    <br>Delete selected rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableExportFeaturesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td>
<td>Export Features<br><i>esri_editing_tableExportFeaturesButton</i> 
                    <br>Active table view
                    <br>Condition: <i>esri_editing_tables_spatialCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableExportTableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td>
<td>Export Table<br><i>esri_editing_tableExportTableButton</i> 
                    <br>Active table view
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableFlashButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br><i>esri_editing_tableFlashButton</i> 
                    <br>Flash in map the feature in the current row within table
                    <br>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableOpenAttachmentsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td>
<td>Manage Attachments<br><i>esri_editing_tableOpenAttachmentsButton</i> 
                    <br>Open Attachments manager for the current row in the table.
                    <br>Condition: <i>esri_editing_tablePane_AttachmentsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tablePanToButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToRow16.png"></span></td>
<td>Pan To<br><i>esri_editing_tablePanToButton</i> 
                    <br>Pan to feature in the current row within table.
                    <br>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tablePanToSelectedButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToSelection16.png"></span></td>
<td>Pan To<br><i>esri_editing_tablePanToSelectedButton</i> 
                    <br>Pan map to selected features within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tablePopupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td>
<td>Pop-up<br><i>esri_editing_tablePopupButton</i> 
                    <br>Show pop-up for this row in the table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSelectAllButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br><i>esri_editing_tableSelectAllButton</i> 
                    <br>Select all rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableselectByAttributeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br><i>esri_editing_tableselectByAttributeButton</i> 
                    <br>Active table view
                    <br>Condition: <i>esri_editing_tableOpenCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSelectRowButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectUnselect16.png"></span></td>
<td>Select/Unselect<br><i>esri_editing_tableSelectRowButton</i> 
                    <br>Toggle selection of this row in the table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSortAscButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ16.png"></span></td>
<td>Sort Ascending<br><i>esri_editing_tableSortAscButton</i> 
                    <br>Sort field ascending
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSortCustomButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom16.png"></span></td>
<td>Custom Sort...<br><i>esri_editing_tableSortCustomButton</i> 
                    <br>Custom field sorting.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSortDescButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortDescendingZA16.png"></span></td>
<td>Sort Descending<br><i>esri_editing_tableSortDescButton</i> 
                    <br>Sort field descending.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableStatisticsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Statistics32.png"></span></td>
<td>Statistics<br><i>esri_editing_tableStatisticsButton</i> 
                    <br>Generate statistics report within table.
                    <br>Condition: <i>esri_editing_tablePane</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSummarizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummaryStatistics32.png"></span></td>
<td>Summarize<br><i>esri_editing_tableSummarizeButton</i> 
                    <br>Create a summary table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableSwitchSelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSwitchSelection16.png"></span></td>
<td>Switch<br><i>esri_editing_tableSwitchSelButton</i> 
                    <br>Switch selected rows within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableZoomToButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoRow16.png"></span></td>
<td>Zoom To<br><i>esri_editing_tableZoomToButton</i> 
                    <br>Zoom to the feature in the current row within table.
                    <br>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_tableZoomToSelectedButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td>
<td>Zoom To<br><i>esri_editing_tableZoomToSelectedButton</i> 
                    <br>Zoom map to selected features within table.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_TangentArcConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTangentArcConstructor32.png"></span></td>
<td>Tangent Curve Segment<br><i>esri_editing_TangentArcConstructor</i> 
                    <br>Sketch line segment as a tangent curve on the map.
                    <br>Condition: <i>esri_editing_LineSketch_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateDelete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br><i>esri_editing_templateDelete</i> 
                    <br>Delete a Feature Template.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateDuplicate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td>
<td>Duplicate<br><i>esri_editing_templateDuplicate</i> 
                    <br>Duplicate a template.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateNewGroup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNewGroup32.png"></span></td>
<td>New Group Template<br><i>esri_editing_templateNewGroup</i> 
                    <br>New Group Template.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br><i>esri_editing_templateProperties</i> 
                    <br>Open template properties.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateRevertOverrides"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Revert changes<br><i>esri_editing_templateRevertOverrides</i> 
                    <br>Revert template attribute overrides in Create Features pane.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_templateSaveAs"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSaveAs32.png"></span></td>
<td>Save As<br><i>esri_editing_templateSaveAs</i> 
                    <br>Save template as a new template.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Switch Gallery Size<br><i>esri_editing_ToggleEditFeaturesGallerySize</i> 
                    <br>Switch Modify Features pane gallery size.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_CreateContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td>
<td>Create Feature<br><i>esri_editing_topology_fix_CreateContextMenuItem</i> 
                    <br>Editing GDB Topology Create Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_DeleteContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete Feature<br><i>esri_editing_topology_fix_DeleteContextMenuItem</i> 
                    <br>Editing GDB Topology Delete Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_ExplodeContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td>
<td>Explode<br><i>esri_editing_topology_fix_ExplodeContextMenuItem</i> 
                    <br>Editing GDB Topology Explode Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_ExtendContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyExtend32.png"></span></td>
<td>Extend<br><i>esri_editing_topology_fix_ExtendContextMenuItem</i> 
                    <br>Editing GDB Topology Extend Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MarkAsErrorContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td>
<td>Clear Exception<br><i>esri_editing_topology_fix_MarkAsErrorContextMenuItem</i> 
                    <br>Editing GDB Topology Mark as Error Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MarkAsExceptionContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td>
<td>Mark as Exception<br><i>esri_editing_topology_fix_MarkAsExceptionContextMenuItem</i> 
                    <br>Editing GDB Topology Mark as Exception Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MergeContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td>
<td>Merge<br><i>esri_editing_topology_fix_MergeContextMenuItem</i> 
                    <br>Editing GDB TopologyMerge Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MergeToLargestContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologymergetolargest32.png"></span></td>
<td>Merge to Largest<br><i>esri_editing_topology_fix_MergeToLargestContextMenuItem</i> 
                    <br>Editing GDB Topology Merge to Largest Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>No Fix Available<br><i>esri_editing_topology_fix_NoFixContextMenuItem</i> 
                    <br>Editing GDB Topology No Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_RemoveOverlapContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td>
<td>Remove Overlap<br><i>esri_editing_topology_fix_RemoveOverlapContextMenuItem</i> 
                    <br>Editing GDB Topology Remove Overlap Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_RemoveSegmentContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td>
<td>Remove Segment<br><i>esri_editing_topology_fix_RemoveSegmentContextMenuItem</i> 
                    <br>Editing GDB Topology Remove Segment Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SimplifyContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologysimplify32.png"></span></td>
<td>Simplify<br><i>esri_editing_topology_fix_SimplifyContextMenuItem</i> 
                    <br>Editing GDB Topology Simplify Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SnapContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingToleranceTool32.png"></span></td>
<td>Snap<br><i>esri_editing_topology_fix_SnapContextMenuItem</i> 
                    <br>Editing GDB Topology Snap Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SplitContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitLineTool32.png"></span></td>
<td>Split<br><i>esri_editing_topology_fix_SplitContextMenuItem</i> 
                    <br>Editing GDB Topology Split Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_topology_fix_TrimContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyTrim32.png"></span></td>
<td>Trim<br><i>esri_editing_topology_fix_TrimContextMenuItem</i> 
                    <br>Editing GDB Topology Trim Feature Fix Method
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Topology Rule...<br><i>esri_editing_topology_fixTool_ShowRuleButton</i> 
                    <br>Fix tool Topology Rule
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_TraceConstructor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td>
<td>Trace<br><i>esri_editing_TraceConstructor</i> 
                    <br>Create a new feature by tracing existing features.
                    <br>Condition: <i>esri_editing_traceConstructor_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_TracingOptions"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Trace Options...<br><i>esri_editing_TracingOptions</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Trace Selected Features<br><i>esri_editing_TracingStartTraceSelected</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Trace Selected Features<br><i>esri_editing_TracingStopTraceSelected</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Toggle Tracing Side<br><i>esri_editing_TracingToggleSide</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_Transform"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAdjust32.png"></span></td>
<td>Transform<br><i>esri_editing_Transform</i> 
                    <br>Transform feature's based on links.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_TraverseCommand"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Traverse32.png"></span></td>
<td>Traverse<br><i>esri_editing_TraverseCommand</i> 
                    <br>Create features by entering a traverse.
                    <br>Condition: <i>esri_editing_EditingMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_TraverseOptions"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Traverse Options...<br><i>esri_editing_TraverseOptions</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_TrimToLengthContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimToLengthConstructor32.png"></span></td>
<td>Trim to Length...<br><i>esri_editing_TrimToLengthContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_ValidateTopology"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateAll32.png"></span></td>
<td>Validate All<br><i>esri_editing_ValidateTopology</i> 
                    
                    <br>Condition: <i>esri_editing_TopologyGDBCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_ValidateTopologyExtent"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent32.png"></span></td>
<td>Validate Extent<br><i>esri_editing_ValidateTopologyExtent</i> 
                    
                    <br>Condition: <i>esri_editing_TopologyGDBCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_VerticalContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingZDirectionConstuctor32.png"></span></td>
<td>Vertical<br><i>esri_editing_VerticalContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editing_WidthContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingWidth32.png"></span></td>
<td>Width...<br><i>esri_editing_WidthContextMenuItem</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_editor_ConflictManagerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionConflictsWindow32.png"></span></td>
<td>Conflict Manager<br><i>esri_editor_ConflictManagerButton</i> 
                    <br>View conflicts present after reconciling for the selected layer, table or datasource's version.
                    <br>Condition: <i>esri_editing_reconcileHasConflicts</i></td > 
</tr>
<tr>
<td><span title="esri_editor_PostVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionPost-32.png"></span></td>
<td>Post<br><i>esri_editor_PostVersionButton</i> 
                    <br>Post the reconciled changes of the selected layer, table or datasource's version to the reconcile target version.
                    <br>Condition: <i>esri_mapping_TOCSelectionValidForPost_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editor_reconcileVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcile32.png"></span></td>
<td>Reconcile<br><i>esri_editor_reconcileVersionButton</i> 
                    <br>Reconcile the selected layer, table or datasource's version against an ancestor version.
                    <br>Condition: <i>esri_mapping_TOCSelectionValidForReconcile_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editor_VersionChangesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChanges32.png"></span></td>
<td>Version Changes<br><i>esri_editor_VersionChangesButton</i> 
                    <br>View changes between the current version and a target version for the selected layer, table or datasource's version.
                    <br>Condition: <i>esri_mapping_TOCSelectionValidForReconcile_condition</i></td > 
</tr>
<tr>
<td><span title="esri_editor_versionRefreshMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td>
<td>Refresh<br><i>esri_editor_versionRefreshMapButton</i> 
                    <br>Refresh the version of the selected layer, table or datasource.
                    <br>Condition: <i>esri_editing_TOCSelectionValidForRefreshCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_OpenRematchTableContextMenuItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses32.png"></span></td>
<td>Rematch Addresses...<br><i>esri_mapping_OpenRematchTableContextMenuItem</i> 
                    
                    <br>Condition: <i>esri_mapping_FeatureLayerRematchAddressesCondition</i></td > 
</tr>
</table>
<h4><a id="geoprocessing">GeoProcessing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_datainterop_newETLTool"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FMEgpTool16.png"></span></td>
<td>Spatial ETL Tool<br><i>esri_datainterop_newETLTool</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_datainterop_startWorkbench"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FME_WB32.png"></span></td>
<td>Workbench<br><i>esri_datainterop_startWorkbench</i> 
                    
                    <br>Condition: <i>esri_geoprocessing_DataInterop_installed</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_ModelTool"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel16.png"></span></td>
<td>Model<br><i>esri_geoprocessing_Add_ModelTool</i> 
                    <br>New Model Tool
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_ScriptTool"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript16.png"></span></td>
<td>Script<br><i>esri_geoprocessing_Add_ScriptTool</i> 
                    <br>New Script Tool
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_Toolset"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolset16.png"></span></td>
<td>Toolset<br><i>esri_geoprocessing_Add_Toolset</i> 
                    <br>New Toolset
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add To Favorites<br><i>esri_geoprocessing_addToFavorities</i> 
                    <br>Add geoprocessing tool to Favorites in Geoprocessing pane
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add To Analysis Gallery<br><i>esri_geoprocessing_addToGallery</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add To Model<br><i>esri_geoprocessing_addToModelBuilder</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_addToolboxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolBoxAdd32.png"></span></td>
<td>Add Toolbox<br><i>esri_geoprocessing_addToolboxButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_addToolboxFromFolderButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add To Project<br><i>esri_geoprocessing_addToolboxFromFolderButton</i> 
                    <br>Geoprocessing toolbox
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_cadDefineProjectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox_Management.png"></span></td>
<td>Define Projection<br><i>esri_geoprocessing_cadDefineProjectionButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Check Syntax...<br><i>esri_geoprocessing_checkPythonToolboxSyntax</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Clear History<br><i>esri_geoprocessing_clearToolHistory</i> 
                    <br>Geoprocessing History
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Copy Python command<br><i>esri_geoprocessing_copy_snippetHistory</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Customize...<br><i>esri_geoprocessing_CustomizeGalleryButton</i> 
                    <br>Analysis gallery
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Decrypt...<br><i>esri_geoprocessing_decryptPyt</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteTool"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_geoprocessing_deleteTool</i> 
                    <br>Geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteToolbox"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_geoprocessing_deleteToolbox</i> 
                    <br>Geoprocessing toolbox
                    <br>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteToolset"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_geoprocessing_deleteToolset</i> 
                    <br>Geoprocessing toolset
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_editCopy"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_geoprocessing_editCopy</i> 
                    <br>Geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Edit<br><i>esri_geoprocessing_editPythonToolbox</i> 
                    <br>Python toolbox
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Edit<br><i>esri_geoprocessing_editTool</i> 
                    <br>Geoprocessing script or model tool
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_editToolboxProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_geoprocessing_editToolboxProperties</i> 
                    <br>Geoprocessing toolbox
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_editToolProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_geoprocessing_editToolProperties</i> 
                    <br>Geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Encrypt...<br><i>esri_geoprocessing_encryptPyt</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_environmentsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td>
<td>Environments<br><i>esri_geoprocessing_environmentsButton</i> 
                    <br>Geoprocessing
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_exportDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td>
<td>Export Features<br><i>esri_geoprocessing_exportDataButton</i> 
                    <br>Selected layer
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_importSymbologyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerImportSymbology32.png"></span></td>
<td>Import<br><i>esri_geoprocessing_importSymbologyButton</i> 
                    <br>Apply Symbology From Layer
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_ItemUnpackOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add to Project<br><i>esri_geoprocessing_ItemUnpackOpenButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_modelBuilderButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td>
<td>ModelBuilder<br><i>esri_geoprocessing_modelBuilderButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_newPythonToolboxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew32.png"></span></td>
<td>New Python Toolbox<br><i>esri_geoprocessing_newPythonToolboxButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_newSelectionLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionLayerCreate32.png"></span></td>
<td>New Selection Layer<br><i>esri_geoprocessing_newSelectionLayerButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_newToolboxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>New Toolbox<br><i>esri_geoprocessing_newToolboxButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Geoprocessing Options<br><i>esri_geoprocessing_openGPOptionsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Open<br><i>esri_geoprocessing_openTool</i> 
                    <br>Geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Open<br><i>esri_geoprocessing_openToolHistory</i> 
                    <br>Geoprocessing tool from History
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_pasteTool"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_geoprocessing_pasteTool</i> 
                    <br>Geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Clear<br><i>esri_geoprocessing_ProjectItem_Tool_clear</i> 
                    <br>Project geoprocessing tool
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_ProjectItem_Toolbox_remove"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_geoprocessing_ProjectItem_Toolbox_remove</i> 
                    <br>Geoprocessing toolbox from Project
                    <br>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_pythonButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow32.png"></span></td>
<td>Python<br><i>esri_geoprocessing_pythonButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_rasterSelectByAttributeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>By Attributes<br><i>esri_geoprocessing_rasterSelectByAttributeButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_removeErrorsFromToolHistory"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove Items With Errors<br><i>esri_geoprocessing_removeErrorsFromToolHistory</i> 
                    <br>Geoprocessing History
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_removeFromFavorities"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_geoprocessing_removeFromFavorities</i> 
                    <br>Remove tool from Geoprocessing pane Favorites
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_removeFromGallery"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_geoprocessing_removeFromGallery</i> 
                    <br>Remove tool from Analysis gallery
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_removeToolHistory"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_geoprocessing_removeToolHistory</i> 
                    <br>Geoprocessing tool from History
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Run<br><i>esri_geoprocessing_runToolFromHistory</i> 
                    <br>Geoprocessing tool from History
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>10.0 Toolbox...<br><i>esri_geoprocessing_saveAsToolbox100</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>10.1/10.2 Toolbox...<br><i>esri_geoprocessing_saveAsToolbox102</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>10.3 Toolbox...<br><i>esri_geoprocessing_saveAsToolbox103</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>10.4 Toolbox...<br><i>esri_geoprocessing_saveAsToolbox104</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByAttributeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br><i>esri_geoprocessing_selectByAttributeButton</i> 
                    <br>Active map view
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByAttributeTableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br><i>esri_geoprocessing_selectByAttributeTableButton</i> 
                    <br>Standalone table
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByLocationButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByLocation32.png"></span></td>
<td>Select By Location<br><i>esri_geoprocessing_selectByLocationButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>View Details<br><i>esri_geoprocessing_showResult</i> 
                    <br>Geoprocessing Result Dialog
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_showToolHistory"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingResultsFolder32.png"></span></td>
<td>History<br><i>esri_geoprocessing_showToolHistory</i> 
                    <br>Open Geoprocessing History
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_spatialJoinsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSpatialJoin32.png"></span></td>
<td>Spatial Join<br><i>esri_geoprocessing_spatialJoinsButton</i> 
                    
                    <br>Condition: <i>esri_mapping_featureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td>
<td>New<br><i>esri_geoprocessing_tableAddFieldButton</i> 
                    <br>Add Field
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddGeometryAttributesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateGeometry32.png"></span></td>
<td>New Geometry Attributes<br><i>esri_geoprocessing_tableAddGeometryAttributesButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddJoinButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsAdd16.png"></span></td>
<td>Add Join<br><i>esri_geoprocessing_tableAddJoinButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddRelateButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesAdd16.png"></span></td>
<td>Add Relate<br><i>esri_geoprocessing_tableAddRelateButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableCalculateFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td>
<td>Calculate Field<br><i>esri_geoprocessing_tableCalculateFieldButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableDeleteFieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td>
<td>Delete<br><i>esri_geoprocessing_tableDeleteFieldButton</i> 
                    <br>Delete Field
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableDisplayXYDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddXYEvent32.png"></span></td>
<td>Display XY Data<br><i>esri_geoprocessing_tableDisplayXYDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleStandaloneTableSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableExportTableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td>
<td>Export Table<br><i>esri_geoprocessing_tableExportTableButton</i> 
                    <br>Selected standalone table
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableGeocodeAddresses"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Geocode Addresses<br><i>esri_geoprocessing_tableGeocodeAddresses</i> 
                    <br>Geocode a table - Context Menu Item
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveAllJoinsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove All Joins<br><i>esri_geoprocessing_tableRemoveAllJoinsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveAllRelatesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove All Relates<br><i>esri_geoprocessing_tableRemoveAllRelatesButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveJoinButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove Join<br><i>esri_geoprocessing_tableRemoveJoinButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveRelateButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove Relate<br><i>esri_geoprocessing_tableRemoveRelateButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_tableSummarizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummary32.png"></span></td>
<td>Summarize<br><i>esri_geoprocessing_tableSummarizeButton</i> 
                    <br>Summary Statistics
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_Toolbox_MakeDefaultButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br><i>esri_geoprocessing_Toolbox_MakeDefaultButton</i> 
                    <br>Geoprocessing Toolbox
                    <br>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_geoprocessing_toolsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td>
<td>Tools<br><i>esri_geoprocessing_toolsButton</i> 
                    <br>Open Geoprocessing pane
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>More Tools...<br><i>esri_geoprocessing_toolsButtonFromGallery</i> 
                    <br>Open Geoprocessing pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_AddSubGroup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td>
<td>Create Group<br><i>esri_modelbuilder_AddSubGroup</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Add To Display<br><i>esri_modelBuilder_addToDisplayOffButton</i> 
                    <br>Add To Display
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelBuilder_addToDisplayOnButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Add To Display<br><i>esri_modelBuilder_addToDisplayOnButton</i> 
                    <br>Remove Add To Display
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_autoLayoutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td>
<td>Auto Layout<br><i>esri_modelbuilder_autoLayoutButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_AutoLayoutGroup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td>
<td>Auto Layout<br><i>esri_modelbuilder_AutoLayoutGroup</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_calculateValueButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Calculate Value<br><i>esri_modelbuilder_calculateValueButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_collectValuesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Collect Values<br><i>esri_modelbuilder_collectValuesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_copyElementButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_modelbuilder_copyElementButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_copyElementsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy<br><i>esri_modelbuilder_copyElementsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_createElementLabelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Create Label<br><i>esri_modelbuilder_createElementLabelButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_createLabelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Create Label<br><i>esri_modelbuilder_createLabelButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_createModelLabelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Label<br><i>esri_modelbuilder_createModelLabelButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_createModelVariableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td>
<td>Variable<br><i>esri_modelbuilder_createModelVariableButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_createVariableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td>
<td>Create Variable...<br><i>esri_modelbuilder_createVariableButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_cutConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_modelbuilder_cutConnectionButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_cutElementButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_modelbuilder_cutElementButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_cutElementsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td>
<td>Cut<br><i>esri_modelbuilder_cutElementsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_dissolveGroup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td>
<td>UnGroup<br><i>esri_modelbuilder_dissolveGroup</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Edit...<br><i>esri_modelbuilder_editProcessToolButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelBuilder_editToolProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br><i>esri_modelBuilder_editToolProperties</i> 
                    <br>ModelBuilder model
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Messages...<br><i>esri_modelbuilder_elementMessagesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_environmentsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td>
<td>Environments<br><i>esri_modelbuilder_environmentsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_exportGroupToModel"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td>
<td>Save as Model<br><i>esri_modelbuilder_exportGroupToModel</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_exportImageButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td>
<td>Export Image<br><i>esri_modelbuilder_exportImageButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_exportReportButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingTextSymbolTabFormatting32.png"></span></td>
<td>Export Report<br><i>esri_modelbuilder_exportReportButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_exportScriptButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript32.png"></span></td>
<td>Export Script<br><i>esri_modelbuilder_exportScriptButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_fitToWindowButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td>
<td>Fit To Window<br><i>esri_modelbuilder_fitToWindowButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_getFieldValueButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Get Field Value<br><i>esri_modelbuilder_getFieldValueButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_groupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td>
<td>Group<br><i>esri_modelbuilder_groupButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Collapse All Groups<br><i>esri_modelbuilder_groupCollapseAll</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Expand All Groups<br><i>esri_modelbuilder_groupExpandAll</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateConditionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>While<br><i>esri_modelbuilder_iterateConditionButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateCountButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>For<br><i>esri_modelbuilder_iterateCountButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateDatasetsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Datasets<br><i>esri_modelbuilder_iterateDatasetsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFeatureClassesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Feature Classes<br><i>esri_modelbuilder_iterateFeatureClassesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFeatureSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Feature Selection<br><i>esri_modelbuilder_iterateFeatureSelectionButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFieldValuesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Field Value<br><i>esri_modelbuilder_iterateFieldValuesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFilesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Files<br><i>esri_modelbuilder_iterateFilesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateMultivalueButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Multivalue<br><i>esri_modelbuilder_iterateMultivalueButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateRastersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Rasters<br><i>esri_modelbuilder_iterateRastersButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateRowSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Row Selection<br><i>esri_modelbuilder_iterateRowSelectionButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateTablesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Tables<br><i>esri_modelbuilder_iterateTablesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateWorkspacesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Workspaces<br><i>esri_modelbuilder_iterateWorkspacesButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextBoldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolBold16.png"></span></td>
<td>Bold<br><i>esri_modelbuilder_labelTextBoldButton</i> 
                    <br>Apply bold formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextCenterJustification"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignHorizontalCenter16.png"></span></td>
<td>Center<br><i>esri_modelbuilder_labelTextCenterJustification</i> 
                    <br>Apply Center Justification formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextDecreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br><i>esri_modelbuilder_labelTextDecreaseSizeButton</i> 
                    <br>Decrease font size of the selected layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextILeftJustification"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignLeft16.png"></span></td>
<td>Left<br><i>esri_modelbuilder_labelTextILeftJustification</i> 
                    <br>Apply Left Justification formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextIncreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br><i>esri_modelbuilder_labelTextIncreaseSizeButton</i> 
                    <br>Increase font size of the selected layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextItalicButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolItalic16.png"></span></td>
<td>Italics<br><i>esri_modelbuilder_labelTextItalicButton</i> 
                    <br>Apply italic formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextRightJustification"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignRight16.png"></span></td>
<td>Right<br><i>esri_modelbuilder_labelTextRightJustification</i> 
                    <br>Apply Right Justification formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextUnderlineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolUnderline16.png"></span></td>
<td>Underline<br><i>esri_modelbuilder_labelTextUnderlineButton</i> 
                    <br>Apply underline formatting to a layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_lockButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockNoColor16.png"></span></td>
<td>Lock<br><i>esri_modelbuilder_lockButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_mergeBranchButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddMergeBranch32.png"></span></td>
<td>Merge Branch<br><i>esri_modelbuilder_mergeBranchButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_NewModelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td>
<td>New<br><i>esri_modelbuilder_NewModelButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_nextExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next<br><i>esri_modelbuilder_nextExtentButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Open...<br><i>esri_modelbuilder_openElementButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_panButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td>
<td>Pan<br><i>esri_modelbuilder_panButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_parameterOffButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Parameter<br><i>esri_modelbuilder_parameterOffButton</i> 
                    <br>Remove ModelBuilder parameter
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Parameter<br><i>esri_modelbuilder_parameterOnButton</i> 
                    <br>Make ModelBuilder parameter
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_parsePathButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Parse Path<br><i>esri_modelbuilder_parsePathButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_pasteElementsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_modelbuilder_pasteElementsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_prevExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous<br><i>esri_modelbuilder_prevExtentButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Rename<br><i>esri_modelbuilder_renameElementButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Rename<br><i>esri_modelbuilder_renameGroup</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_runModelButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Run<br><i>esri_modelbuilder_runModelButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_runProcessButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Run<br><i>esri_modelbuilder_runProcessButton</i> 
                    <br>ModelBuilder process
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_saveAsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save As<br><i>esri_modelbuilder_saveAsButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_saveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td>
<td>Save<br><i>esri_modelbuilder_saveButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_selectAllButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td>
<td>Select All<br><i>esri_modelbuilder_selectAllButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_selectAllGroupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td>
<td>Select All<br><i>esri_modelbuilder_selectAllGroupButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_selectButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderSelect16.png"></span></td>
<td>Select<br><i>esri_modelbuilder_selectButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_selectDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Select Data<br><i>esri_modelbuilder_selectDataButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_stopButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddStop32.png"></span></td>
<td>Stop<br><i>esri_modelbuilder_stopButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_ungroupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td>
<td>UnGroup<br><i>esri_modelbuilder_ungroupButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_unlockButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnLockNoColor16.png"></span></td>
<td>Unlock<br><i>esri_modelbuilder_unlockButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_validateButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Validate<br><i>esri_modelbuilder_validateButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_zoomInButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Zoom in<br><i>esri_modelbuilder_zoomInButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
<tr>
<td><span title="esri_modelbuilder_zoomOutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Zoom out<br><i>esri_modelbuilder_zoomOutButton</i> 
                    <br>ModelBuilder
                    <br>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td > 
</tr>
</table>
<h4><a id="layouts">Layouts</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_layouts_activateMap"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ActivateMapFrame32.png"></span></td>
<td>Activate<br><i>esri_layouts_activateMap</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add Guide<br><i>esri_layouts_addGuide</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Add Guides...<br><i>esri_layouts_addGuides</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_addToSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd16.png"></span></td>
<td>Add to Current Selection<br><i>esri_layouts_addToSelectionButton</i> 
                    <br>Add to current selection in the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignBottom"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignBottom16.png"></span></td>
<td>Align Bottom<br><i>esri_layouts_alignBottom</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignCenter"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignCenter16.png"></span></td>
<td>Align Center<br><i>esri_layouts_alignCenter</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignLeft"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignLeft16.png"></span></td>
<td>Align Left<br><i>esri_layouts_alignLeft</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignMiddle"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignMiddle16.png"></span></td>
<td>Align Middle<br><i>esri_layouts_alignMiddle</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignRight"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignRight16.png"></span></td>
<td>Align Right<br><i>esri_layouts_alignRight</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_alignTop"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignTop16.png"></span></td>
<td>Align Top<br><i>esri_layouts_alignTop</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Align to Page<br><i>esri_layouts_alignToPage</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_andSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodSelect16.png"></span></td>
<td>Select From Current Selection<br><i>esri_layouts_andSelectionButton</i> 
                    <br>Select from current selection in the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_backgroundStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_backgroundStyleButton</i> 
                    <br>Background styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_borderStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_borderStyleButton</i> 
                    <br>Border styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_clearSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td>
<td>Clear Selection<br><i>esri_layouts_clearSelectionButton</i> 
                    <br>Clear all selected elements in the layout.
                    <br>Condition: <i>esri_layouts_selectedElementsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_colorNullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Fill Color<br><i>esri_layouts_colorNullButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_colorSelectorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br><i>esri_layouts_colorSelectorButton</i> 
                    <br>Choose fill color of the element in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_ConvertToGraphicsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutConvertToGraphics16.png"></span></td>
<td>Convert To Graphics<br><i>esri_layouts_ConvertToGraphicsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_createNewSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodNew16.png"></span></td>
<td>Create New Selection<br><i>esri_layouts_createNewSelectionButton</i> 
                    <br>Create new selection in the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Custom page size...<br><i>esri_layouts_customNewLayoutButton</i> 
                    <br>Create a new layout using a custom page size.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Custom page size...<br><i>esri_layouts_customPageSizeButton</i> 
                    <br>Set a custom page size.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Select page from printer...<br><i>esri_layouts_customPageSizeFromPrinter</i> 
                    <br>Copy page size from a printer.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_deactivateMap"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td>
<td>Close Activation<br><i>esri_layouts_deactivateMap</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultLineStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultLineStyleButton</i> 
                    <br>Default line style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultMapGridStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultMapGridStyleButton</i> 
                    <br>Default grid style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultNorthArrowStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultNorthArrowStyleButton</i> 
                    <br>Default north arrow style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultPointStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultPointStyleButton</i> 
                    <br>Default point style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultPolygonStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultPolygonStyleButton</i> 
                    <br>Default polygon style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultScaleBarStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultScaleBarStyleButton</i> 
                    <br>Default scalebar style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defaultTextStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_defaultTextStyleButton</i> 
                    <br>Default text style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_defineSeries"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td>
<td>Map Series<br><i>esri_layouts_defineSeries</i> 
                    <br>Define a map series on the layout
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_distributeHorizontally"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeHorizontally16.png"></span></td>
<td>Distribute Horizontally<br><i>esri_layouts_distributeHorizontally</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_distributeVertically"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeVertically16.png"></span></td>
<td>Distribute Vertically<br><i>esri_layouts_distributeVertically</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editCopyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_layouts_editCopyButton</i> 
                    <br>Copy the selected layout elements to clipboard.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editCutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_layouts_editCutButton</i> 
                    <br>Cut the selected layout elements to clipboard.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br><i>esri_layouts_editDeleteButton</i> 
                    <br>Delete the selected layout elements.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editPasteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_layouts_editPasteButton</i> 
                    <br>Paste elements onto the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editPasteSpecialButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste Special<br><i>esri_layouts_editPasteSpecialButton</i> 
                    <br>Paste elements onto the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_editTextButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Edit Text<br><i>esri_layouts_editTextButton</i> 
                    <br>Edit the text of the selected element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_exportMapSeries"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport16.png"></span></td>
<td>Export to File...<br><i>esri_layouts_exportMapSeries</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_groupSelectedElementsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementGroup16.png"></span></td>
<td>Group<br><i>esri_layouts_groupSelectedElementsButton</i> 
                    <br>Group elements in the layout.
                    <br>Condition: <i>esri_layouts_canGroupElementsCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Import a layout file...<br><i>esri_layouts_importLayoutFile</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_layoutPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_layouts_layoutPropertiesButton</i> 
                    <br>Properties for the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_lineStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_lineStyleButton</i> 
                    <br>Line styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_mapGridStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_mapGridStyleButton</i> 
                    <br>Grid styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_mapSeriesPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_layouts_mapSeriesPropertiesButton</i> 
                    <br>Properties for the map series.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_mapSeriesRefreshButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesRefresh32.png"></span></td>
<td>Refresh<br><i>esri_layouts_mapSeriesRefreshButton</i> 
                    <br>Refresh the map series
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_navigateContext"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td>
<td>Navigate<br><i>esri_layouts_navigateContext</i> 
                    <br>Navigate the layout (Context menu)
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_newExtentIndicatorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td>
<td>Extent Indicator<br><i>esri_layouts_newExtentIndicatorButton</i> 
                    <br>Create a new extent indicator on the default map frame.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_newMapFrameButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew32.png"></span></td>
<td>Map Frame<br><i>esri_layouts_newMapFrameButton</i> 
                    <br>Create a new map frame on the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_newNorthArrowButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td>
<td>North Arrow<br><i>esri_layouts_newNorthArrowButton</i> 
                    <br>Create a new North Arrow on the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_newScaleBarButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td>
<td>Scale Bar<br><i>esri_layouts_newScaleBarButton</i> 
                    <br>Create a new scale bar on the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_northArrowStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_northArrowStyleButton</i> 
                    <br>North arrow styles.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Selection<br><i>esri_layouts_openSelectionSettings</i> 
                    <br>Options for selecting elements in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_outlineColorNullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Outline Color<br><i>esri_layouts_outlineColorNullButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_outlineColorSelectorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br><i>esri_layouts_outlineColorSelectorButton</i> 
                    <br>Choose outline color of the element in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageFixedZoomInButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomIn16.png"></span></td>
<td>Fixed Zoom In<br><i>esri_layouts_pageFixedZoomInButton</i> 
                    <br>Zoom in on a layout.
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageFixedZoomOutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomOut16.png"></span></td>
<td>Fixed Zoom Out<br><i>esri_layouts_pageFixedZoomOutButton</i> 
                    <br>Zoom out on a layout.
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageNavigate"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td>
<td>Navigate to page<br><i>esri_layouts_pageNavigate</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageNavigateButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td>
<td>Navigate<br><i>esri_layouts_pageNavigateButton</i> 
                    <br>Navigate the layout in an activated view.
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageNextExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td>
<td>Next Extent<br><i>esri_layouts_pageNextExtentButton</i> 
                    <br>Go to next layout extent.
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pagePrevExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td>
<td>Previous Extent<br><i>esri_layouts_pagePrevExtentButton</i> 
                    <br>Set layout to previous extent.
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageZoom100PercentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomTo100Percent16.png"></span></td>
<td>Zoom 100%<br><i>esri_layouts_pageZoom100PercentButton</i> 
                    
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageZoomFullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td>
<td>Zoom to Page<br><i>esri_layouts_pageZoomFullButton</i> 
                    
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageZoomPageWidthButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPageWidth16.png"></span></td>
<td>Page Width<br><i>esri_layouts_pageZoomPageWidthButton</i> 
                    
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pageZoomToSelected"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td>
<td>Zoom To Selected<br><i>esri_layouts_pageZoomToSelected</i> 
                    
                    <br>Condition: <i>esri_layouts_selectedElementsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_pointStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_pointStyleButton</i> 
                    <br>Point styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_polygonStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_polygonStyleButton</i> 
                    <br>Polygon styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectContainer_ImportPAGX"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br><i>esri_layouts_projectContainer_ImportPAGX</i> 
                    <br>Import layout PAGX file.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectContainer_NewLayout"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew16.png"></span></td>
<td>New Layout<br><i>esri_layouts_projectContainer_NewLayout</i> 
                    <br>Create a new layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectItem_ExportLayout"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td>
<td>Export to File...<br><i>esri_layouts_projectItem_ExportLayout</i> 
                    <br>Export layout to file.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectItem_LayoutProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_layouts_projectItem_LayoutProperties</i> 
                    <br>Layout properties.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectItem_OpenLayoutView"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td>
<td>Open<br><i>esri_layouts_projectItem_OpenLayoutView</i> 
                    <br>Open layout view.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_projectItem_RemoveLayout"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_layouts_projectItem_RemoveLayout</i> 
                    <br>Delete layout.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Remove All Guides<br><i>esri_layouts_removeAllGuides</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_removeExtentIndicatorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br><i>esri_layouts_removeExtentIndicatorButton</i> 
                    <br>Remove the extent indicator.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_removeFromSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodRemove16.png"></span></td>
<td>Remove From Current Selection<br><i>esri_layouts_removeFromSelectionButton</i> 
                    <br>Remove from current selection in the layout.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_removeGridButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br><i>esri_layouts_removeGridButton</i> 
                    <br>Remove the grid from the map frame.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Remove Guide<br><i>esri_layouts_removeGuide</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_removeLegendItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br><i>esri_layouts_removeLegendItemButton</i> 
                    <br>Remove the legend item.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Create an empty map frame<br><i>esri_layouts_reshapeMapFrameSource_Empty</i> 
                    
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Create a new map<br><i>esri_layouts_reshapeMapFrameSource_New</i> 
                    
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Use selected map in project window<br><i>esri_layouts_reshapeMapFrameSource_Project</i> 
                    
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Show properties after sketching<br><i>esri_layouts_reshapeMapFrameSource_Properties</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_saveAsStyle"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td>
<td>Save to Style<br><i>esri_layouts_saveAsStyle</i> 
                    <br>Save selected layout element to a style.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_scaleBarStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_scaleBarStyleButton</i> 
                    <br>ScaleBar styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_selectAllButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td>
<td>Select All<br><i>esri_layouts_selectAllButton</i> 
                    <br>Select all elements on the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_selectContext"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td>
<td>Select<br><i>esri_layouts_selectContext</i> 
                    <br>Select layout elements using a rectangle.
                    <br>Condition: <i>esri_layouts_layoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Select page from printer...<br><i>esri_layouts_selectPageFromPrinter</i> 
                    <br>Select page size from a printer.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Set as Default<br><i>esri_layouts_setDefaultSymbol</i> 
                    
                    <br>Condition: <i>esri_layouts_singleElementSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_shadowStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_shadowStyleButton</i> 
                    <br>Shadow styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showBackgroundStyleDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Background<br><i>esri_layouts_showBackgroundStyleDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showBorderStyleDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Border<br><i>esri_layouts_showBorderStyleDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showElementDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br><i>esri_layouts_showElementDockPaneButton</i> 
                    <br>Show layout element properties in dock pane.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showElementDockPaneButtonForView"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Element<br><i>esri_layouts_showElementDockPaneButtonForView</i> 
                    
                    <br>Condition: <i>esri_layouts_condition</i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showExtentIndicatorLeaderButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Leader16.png"></span></td>
<td>Show/Hide Leader<br><i>esri_layouts_showExtentIndicatorLeaderButton</i> 
                    <br>Show a leader from the extent indicator to the source map frame.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Guides<br><i>esri_layouts_showHideGuides</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Rulers<br><i>esri_layouts_showHideRulers</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showLeader"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Leader16.png"></span></td>
<td>Show/Hide Leader<br><i>esri_layouts_showLeader</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showLineSymbolDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br><i>esri_layouts_showLineSymbolDockPaneButton</i> 
                    <br>Format the line symbol in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showNorthArrowStyleDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format North Arrow<br><i>esri_layouts_showNorthArrowStyleDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showPointSymbolDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br><i>esri_layouts_showPointSymbolDockPaneButton</i> 
                    <br>Format the point symbol in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showPolygonSymbolDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br><i>esri_layouts_showPolygonSymbolDockPaneButton</i> 
                    <br>Format the polygon symbol in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showScaleBarStyleDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Scale Bar<br><i>esri_layouts_showScaleBarStyleDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showShadowStyleDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Shadow<br><i>esri_layouts_showShadowStyleDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_showTextSymbolDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Text Symbol<br><i>esri_layouts_showTextSymbolDockPaneButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_textColorNullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Text Color<br><i>esri_layouts_textColorNullButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_textColorSelectorButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br><i>esri_layouts_textColorSelectorButton</i> 
                    <br>Choose the text color of the element in the layout.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_textStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br><i>esri_layouts_textStyleButton</i> 
                    <br>Text styles.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_textSymbolDecreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br><i>esri_layouts_textSymbolDecreaseSizeButton</i> 
                    <br>Decrease font size of the selected layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_textSymbolIncreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br><i>esri_layouts_textSymbolIncreaseSizeButton</i> 
                    <br>Increase font size of the selected layout element.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_layouts_ungroupSelectedElementsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementUnGroup16.png"></span></td>
<td>Ungroup<br><i>esri_layouts_ungroupSelectedElementsButton</i> 
                    <br>Ungroup elements in the layout.
                    <br>Condition: <i>esri_layouts_selectedGroupElementsCondition</i></td > 
</tr>
</table>
<h4><a id="mapping">Mapping</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_domainview_commitButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br><i>esri_domainview_commitButton</i> 
                    <br>Save edits to the current domains view.
                    <br>Condition: <i>esri_mapping_domainsView_hasEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_domainview_createnewdomainButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainNew32.png"></span></td>
<td>New Domain<br><i>esri_domainview_createnewdomainButton</i> 
                    <br>Creates a new domain in the current domains view.
                    <br>Condition: <i>esri_license_hasStandardLicenseOrDatasourceIsFileGDBCondition</i></td > 
</tr>
<tr>
<td><span title="esri_domainview_editCopyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_domainview_editCopyButton</i> 
                    <br>Copy the selected domain to the clipboard.
                    <br>Condition: <i>esri_mapping_domainsView_selectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_domainview_editCutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_domainview_editCutButton</i> 
                    <br>Cut the selected domain to the clipboard.
                    <br>Condition: <i>esri_mapping_domainsView_cutCondition</i></td > 
</tr>
<tr>
<td><span title="esri_domainview_editDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br><i>esri_domainview_editDeleteButton</i> 
                    <br>Deletes the selected domain or selected coded value(s).
                    <br>Condition: <i>esri_mapping_domainsView_deleteCondition</i></td > 
</tr>
<tr>
<td><span title="esri_domainview_editPasteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_domainview_editPasteButton</i> 
                    <br>Paste the copied domain from the clipboard.
                    <br>Condition: <i>esri_mapping_domainsView_copiedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_editing_selectAllInLayer"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>Select All In Layer<br><i>esri_editing_selectAllInLayer</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_fieldsview_commitButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br><i>esri_fieldsview_commitButton</i> 
                    <br>Save edits to the current fields view.
                    <br>Condition: <i>esri_mapping_fieldsView_hasEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_fieldsview_createnewfieldButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldNew32.png"></span></td>
<td>New Field<br><i>esri_fieldsview_createnewfieldButton</i> 
                    <br>Create a new field in the current table or class.
                    <br>Condition: <i>esri_mapping_fieldsView_canAdd</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_domainsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br><i>esri_fieldview_domainsButton</i> 
                    <br>Open domains view from the current fields view.
                    <br>Condition: <i>esri_mapping_fieldsView_canOpenDomains</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_editCopyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_fieldview_editCopyButton</i> 
                    <br>Copy the selected field to the clipboard.
                    <br>Condition: <i>esri_mapping_fieldsView_selectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_editCutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_fieldview_editCutButton</i> 
                    <br>Cut the selected field to the clipboard.
                    <br>Condition: <i>esri_mapping_fieldsView_cutCondition</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_editDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br><i>esri_fieldview_editDeleteButton</i> 
                    <br>Delete the selected field.
                    <br>Condition: <i>esri_mapping_fieldsView_deleteCondition</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_editPasteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_fieldview_editPasteButton</i> 
                    <br>Paste copied field from clipboard.
                    <br>Condition: <i>esri_mapping_fieldsView_copiedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_fieldview_subtypesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td>
<td>Subtypes<br><i>esri_fieldview_subtypesButton</i> 
                    <br>Open subtypes view from the current fields view.
                    <br>Condition: <i>esri_mapping_fieldsView_canOpenSubtypes</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addArchiveTableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Add_Archive_Table32.png"></span></td>
<td>Add Archive<br><i>esri_mapping_addArchiveTableButton</i> 
                    <br>Add archive table for the selected map member.
                    <br>Condition: <i>esri_mapping_mapMemberSelectedIsArchiveEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addCoreStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add System Style<br><i>esri_mapping_addCoreStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addCoverageDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>Add From Coverage<br><i>esri_mapping_addCoverageDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Add custom...<br><i>esri_mapping_addCustomRasterProcessingTemplateButton</i> 
                    <br>Add custom raster processing template
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addCustomStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add Style<br><i>esri_mapping_addCustomStyleButton</i> 
                    <br>Add existing style to project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add Data<br><i>esri_mapping_addDataButton</i> 
                    <br>Add data to map
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addFileDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>Add From File<br><i>esri_mapping_addFileDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addFromFileButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>From File<br><i>esri_mapping_addFromFileButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addGeoDatabaseDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Add From Geodatabase<br><i>esri_mapping_addGeoDatabaseDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addQueryLayerDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQueryLayer32.png"></span></td>
<td>Add From Query Layer<br><i>esri_mapping_addQueryLayerDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addSelectedRastersToViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Map<br><i>esri_mapping_addSelectedRastersToViewButton</i> 
                    <br>Add selected rasters as new group layer
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addServiceDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>Add From Service<br><i>esri_mapping_addServiceDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addToFavoritesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericStarGreen16.png"></span></td>
<td>Add to Favorites<br><i>esri_mapping_addToFavoritesButton</i> 
                    <br>Save style item to favorites
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_addXYDataButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoToXY32.png"></span></td>
<td>Add From XY Coordinate Data<br><i>esri_mapping_addXYDataButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_adjustableAppendTransitionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimAdjustableTransition32.png"></span></td>
<td>Adjustable<br><i>esri_mapping_adjustableAppendTransitionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_animationExportButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimExportMovie32.png"></span></td>
<td>Movie<br><i>esri_mapping_animationExportButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_animationLockViewSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrame32.png"></span></td>
<td>Lock View Size<br><i>esri_mapping_animationLockViewSizeButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_animationPreviewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimPreviewFrame32.png"></span></td>
<td>Preview<br><i>esri_mapping_animationPreviewButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_animationRemoveTrack"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Remove<br><i>esri_mapping_animationRemoveTrack</i> 
                    <br>Delete animation
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_animationTimelineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimTrackEdit32.png"></span></td>
<td>Timeline<br><i>esri_mapping_animationTimelineButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_annotateSelectedButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionAnnotateSelected32.png"></span></td>
<td>Annotate Selected<br><i>esri_mapping_annotateSelectedButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Append<br><i>esri_mapping_appendTransitionButton</i> 
                    <br>Animation keyframe
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_basemapConvertButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert Basemap<br><i>esri_mapping_basemapConvertButton</i> 
                    
                    <br>Condition: <i>esri_mapping_BasemapConvertCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_bringForwardButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_Forward32.png"></span></td>
<td>Bring Forward<br><i>esri_mapping_bringForwardButton</i> 
                    <br>Bring layer forward
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_bringToFrontButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td>
<td>Bring To Front<br><i>esri_mapping_bringToFrontButton</i> 
                    <br>Bring layer to front
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_browseThumbnailButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br><i>esri_mapping_browseThumbnailButton</i> 
                    <br>Import thumbnail for the selected item; on ribbon
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_changeTimeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td>
<td>Change Moment<br><i>esri_mapping_changeTimeButton</i> 
                    <br>Change the time moment for the selected datasource.
                    <br>Condition: <i>esri_mapping_dataSourceSelectedIsVersionableCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_changeVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeVersion32.png"></span></td>
<td>Change Version<br><i>esri_mapping_changeVersionButton</i> 
                    <br>Change the version for the selected datasource.
                    <br>Condition: <i>esri_mapping_dataSourceSelectedIsVersionableCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_ClearFeatureCacheButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearFeatureCache32.png"></span></td>
<td>Clear Feature Cache<br><i>esri_mapping_ClearFeatureCacheButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_clearLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear Selection<br><i>esri_mapping_clearLayerSelectionButton</i> 
                    <br>Clear layer selection
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_ClearMapReferenceScale"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Reference Scale<br><i>esri_mapping_ClearMapReferenceScale</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_clearSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td>
<td>Clear<br><i>esri_mapping_clearSelectionButton</i> 
                    <br>Clear feature selection
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_clearSelectionLasPointsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td>
<td>Clear<br><i>esri_mapping_clearSelectionLasPointsButton</i> 
                    <br>Clear LAS points selection
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_clearTableRecordSelection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td>
<td>Clear<br><i>esri_mapping_clearTableRecordSelection</i> 
                    <br>Clear selected rows
                    <br>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_constraintsOnButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDynamicConstraintsToggle32.png"></span></td>
<td>Constraints<br><i>esri_mapping_constraintsOnButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_copyRecordsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionCopySelectedFeatures32.png"></span></td>
<td>Copy Records<br><i>esri_mapping_copyRecordsButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_copySelectedLayersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_mapping_copySelectedLayersButton</i> 
                    <br>Copy layers to clipboard
                    <br>Condition: <i>esri_mapping_canCopySelectedLayersCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_copyStyleItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_mapping_copyStyleItemButton</i> 
                    <br>Copy style item to clipboard
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_createBookmark"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkCreateStar32.png"></span></td>
<td>New Bookmark...<br><i>esri_mapping_createBookmark</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>New Mosaic<br><i>esri_mapping_createMosaicDatasetButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_createNewVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td>
<td>New Version<br><i>esri_mapping_createNewVersionButton</i> 
                    <br>Creates a new version off the currently selected datasource version with the option to then change to the new version.
                    <br>Condition: <i>esri_mapping_itemSelectedIsVersionableAndNoEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_createThumbnail"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create Thumbnail<br><i>esri_mapping_createThumbnail</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_createThumbnailButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create<br><i>esri_mapping_createThumbnailButton</i> 
                    <br>Create thumbnail on the selected item; on ribbon
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Custom<br><i>esri_mapping_customBandCombinationButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_cutStyleItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_mapping_cutStyleItemButton</i> 
                    <br>Cut selected style item to clipboard
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_deleteStyleItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_mapping_deleteStyleItemButton</i> 
                    <br>Delete selected style item
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_depthPriorityButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td>
<td>Depth Priority<br><i>esri_mapping_depthPriorityButton</i> 
                    <br>Depth Priority Dialog
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_designPopupsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td>
<td>Configure Pop-ups<br><i>esri_mapping_designPopupsButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleMapMemberSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_DisableFeatureCacheButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DisableFeatureCache32.png"></span></td>
<td>Disable Feature Cache<br><i>esri_mapping_DisableFeatureCacheButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_disablePopupsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PopupCancel16.png"></span></td>
<td>Disable Pop-ups<br><i>esri_mapping_disablePopupsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_edgeSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEdge32.png"></span></td>
<td>Edge Snapping<br><i>esri_mapping_edgeSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_elementSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingElement16.png"></span></td>
<td>Element Snapping<br><i>esri_mapping_elementSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_enableAnimationButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimBuild32.png"></span></td>
<td>Add<br><i>esri_mapping_enableAnimationButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_EnableFeatureCacheButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EnableFeatureCache32.png"></span></td>
<td>Enable Feature Cache<br><i>esri_mapping_EnableFeatureCacheButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_enablePopupsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool16.png"></span></td>
<td>Enable Pop-ups<br><i>esri_mapping_enablePopupsButton</i> 
                    <br>Enable layer pop-ups
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_endSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEnd32.png"></span></td>
<td>End Snapping<br><i>esri_mapping_endSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_exploreContext"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td>
<td>Explore<br><i>esri_mapping_exploreContext</i> 
                    <br>Activate explore tool
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_extrudedPathFeedbackButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackExtruded32.png"></span></td>
<td>Extruded Path and Keyframes<br><i>esri_mapping_extrudedPathFeedbackButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_filterByVariablesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterIScientificVariables32.png"></span></td>
<td>Variables<br><i>esri_mapping_filterByVariablesButton</i> 
                    <br>Filter by variables
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_fixedAppendTransitionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFixedTransition32.png"></span></td>
<td>Fixed<br><i>esri_mapping_fixedAppendTransitionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_fixedZoomInButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Fixed Zoom In<br><i>esri_mapping_fixedZoomInButton</i> 
                    <br>Fixed zoom in
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_fixedZoomOutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Fixed Zoom Out<br><i>esri_mapping_fixedZoomOutButton</i> 
                    <br>Fixed zoom out
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_flashSelectedKMLPlacemarks"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/KMLFlashPlacemark32.png"></span></td>
<td>Flash placemark<br><i>esri_mapping_flashSelectedKMLPlacemarks</i> 
                    <br>Flashes the selected KML placemarks in the TOC.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_GISServerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>GIS Server<br><i>esri_mapping_GISServerButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_globe3DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td>
<td>Global<br><i>esri_mapping_globe3DViewButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_gotoXY"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GoToXY16.png"></span></td>
<td>Go To XY<br><i>esri_mapping_gotoXY</i> 
                    
                    <br>Condition: <i>esri_mapping_disabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_gridOnButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/editingbackgroundgridtoggle32.png"></span></td>
<td>Grid<br><i>esri_mapping_gridOnButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_groupSelectedLayersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroup16.png"></span></td>
<td>Group<br><i>esri_mapping_groupSelectedLayersButton</i> 
                    <br>Create new group layer
                    <br>Condition: <i>esri_mapping_CanGroupSelectedLayersCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_guideSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td>
<td>Guide Snapping<br><i>esri_mapping_guideSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_layoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_historicalViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td>
<td>Historical Moments<br><i>esri_mapping_historicalViewButton</i> 
                    <br>Open the historical viewer for the selected datasource.
                    <br>Condition: <i>esri_license_hasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_hopAppendTransitionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimHopTransition32.png"></span></td>
<td>Hop<br><i>esri_mapping_hopAppendTransitionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importFileStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br><i>esri_mapping_importFileStyleButton</i> 
                    <br>Import existing style file to project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importFileStylxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Style<br><i>esri_mapping_importFileStylxButton</i> 
                    <br>Add style to project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td>
<td>Import Map<br><i>esri_mapping_importMapButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importMapLocalButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td>
<td>Import<br><i>esri_mapping_importMapLocalButton</i> 
                    <br>Import existing document
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importPortalStylxButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Style<br><i>esri_mapping_importPortalStylxButton</i> 
                    <br>Add style to project on project pane context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br><i>esri_mapping_importStyleButton</i> 
                    <br>Import existing style to project on project pane context menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importStyleButton2"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport16.png"></span></td>
<td>Import<br><i>esri_mapping_importStyleButton2</i> 
                    <br>Import existing style to project on ribbon
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_importThumbnail"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td>
<td>Import Thumbnail<br><i>esri_mapping_importThumbnail</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Visible Layers<br><i>esri_mapping_infoAllLayersButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_infographicSettingsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ConfigureInfographics32.png"></span></td>
<td>Configure Infographics<br><i>esri_mapping_infographicSettingsButton</i> 
                    
                    <br>Condition: <i>esri_mapping_infographic_signedIn_condition</i></td > 
</tr>
<tr>
<td></td> 
<td>Selectable Layers<br><i>esri_mapping_infoSelectableLayersButton</i> 
                    <br>View pop-up information from selectable layers
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Selected in Contents<br><i>esri_mapping_infoSelectedTOCButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Topmost Layer<br><i>esri_mapping_infoTopmostLayerButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_intersectionSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingIntersection32.png"></span></td>
<td>Intersection Snapping<br><i>esri_mapping_intersectionSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_keyFeedbackButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKey32.png"></span></td>
<td>Keyframes<br><i>esri_mapping_keyFeedbackButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_keyPathFeedbackButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKeyPath32.png"></span></td>
<td>Path and Keyframes<br><i>esri_mapping_keyPathFeedbackButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelAbbreviationDictionariesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingAbbreviationDictionary16.png"></span></td>
<td>Abbreviation Dictionaries...<br><i>esri_mapping_labelAbbreviationDictionariesButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassClearScalesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Limits<br><i>esri_mapping_labelClassClearScalesButton</i> 
                    <br>Draw label class at all zoom levels
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Create Label Class...<br><i>esri_mapping_labelClassCreateButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Create...<br><i>esri_mapping_labelClassCreateSelectedButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassExpressionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingTabExpression16.png"></span></td>
<td>Expression<br><i>esri_mapping_labelClassExpressionButton</i> 
                    <br>Set label expression
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingManager32.png"></span></td>
<td>Labeling Properties...<br><i>esri_mapping_labelClassPropertiesButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Remove All But This<br><i>esri_mapping_labelClassRemoveAllButThisButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Remove Label Class<br><i>esri_mapping_labelClassRemoveButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Remove<br><i>esri_mapping_labelClassRemoveSelectedButton</i> 
                    <br>Remove label class from layer
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Rename Label Class...<br><i>esri_mapping_labelClassRenameButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelClassSQLQueryButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQuery16.png"></span></td>
<td>SQL Query<br><i>esri_mapping_labelClassSQLQueryButton</i> 
                    <br>Set SQL query for current label class
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Use Maplex Label Engine<br><i>esri_mapping_labelEngineButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Draft Quality<br><i>esri_mapping_labelEngineQualityButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelFeatureLayerEnableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td>
<td>Label<br><i>esri_mapping_labelFeatureLayerEnableButton</i> 
                    <br>Enable labeling
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelKeyNumberingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingKeyNumbering16.png"></span></td>
<td>Key Numbering...<br><i>esri_mapping_labelKeyNumberingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelKMLLayerEnableButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td>
<td>Label<br><i>esri_mapping_labelKMLLayerEnableButton</i> 
                    <br>Enable labeling
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelPauseButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPause16.png"></span></td>
<td>Pause<br><i>esri_mapping_labelPauseButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelPriorityRankingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPriorityRanking16.png"></span></td>
<td>Priorities...<br><i>esri_mapping_labelPriorityRankingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelTextSymbolDecreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br><i>esri_mapping_labelTextSymbolDecreaseSizeButton</i> 
                    <br>Decrease label class font size
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelTextSymbolIncreaseSizeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br><i>esri_mapping_labelTextSymbolIncreaseSizeButton</i> 
                    <br>Increase label class font size
                    <br>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelToAnnotationButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td>
<td>Labels to Annotation<br><i>esri_mapping_labelToAnnotationButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelViewUnplacedButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingViewUnplaced16.png"></span></td>
<td>View Unplaced<br><i>esri_mapping_labelViewUnplacedButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_labelWeightRankingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingWeightRanking16.png"></span></td>
<td>Weights...<br><i>esri_mapping_labelWeightRankingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerClearScalesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Limits<br><i>esri_mapping_layerClearScalesButton</i> 
                    <br>Draw layer at all zoom levels
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerDisplayFilters"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Filter32.png"></span></td>
<td>Display Filters<br><i>esri_mapping_layerDisplayFilters</i> 
                    <br>Open the display filters pane
                    <br>Condition: <i>esri_mapping_FeatureLayerIn2DMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerExtrusionExpressionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery16.png"></span></td>
<td>Layer Extrusion<br><i>esri_mapping_layerExtrusionExpressionButton</i> 
                    <br>Set layer extrusion
                    <br>Condition: <i>esri_mapping_layerExtrusionCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_layerFlickerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsFlicker16.png"></span></td>
<td>Flicker Button<br><i>esri_mapping_layerFlickerButton</i> 
                    <br>Enable flicker for layer
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_linearAppendTransitionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimLinearTransition32.png"></span></td>
<td>Linear<br><i>esri_mapping_linearAppendTransitionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_localFeatureCacheClearCache"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Clear Feature Cache<br><i>esri_mapping_localFeatureCacheClearCache</i> 
                    <br>Clears any feature cache
                    <br>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_localFeatureCacheFillCache"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>Cache Features<br><i>esri_mapping_localFeatureCacheFillCache</i> 
                    <br>Caches features for current extent
                    <br>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Candidate Pop-up<br><i>esri_mapping_locateCandidatePopup</i> 
                    <br>See geocoded candidate information
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_locateReverseGeocode"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td>
<td>What's here?<br><i>esri_mapping_locateReverseGeocode</i> 
                    <br>Find Address or Place from location - Context Menu Item
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_lockToSelectedRastersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td>
<td>Lock To Selection<br><i>esri_mapping_lockToSelectedRastersButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_makeOnlySelectableLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySelectableLayer32.png"></span></td>
<td>Make this the only selectable layer<br><i>esri_mapping_makeOnlySelectableLayerButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_makeOnlySnappableLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySnappableLayer32.png"></span></td>
<td>Make this the only snappable layer<br><i>esri_mapping_makeOnlySnappableLayerButton</i> 
                    
                    <br>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_ManageStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel16.png"></span></td>
<td>Manage<br><i>esri_mapping_ManageStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_map2DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td>
<td>Map<br><i>esri_mapping_map2DViewButton</i> 
                    <br>View map in 2D
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenu_ExportMap"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td>
<td>Export To File...<br><i>esri_mapping_mapContextMenu_ExportMap</i> 
                    <br>Export map to file
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenu_SaveAsWebMap"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td>
<td>Save As Web Map...<br><i>esri_mapping_mapContextMenu_SaveAsWebMap</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuContainmentViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContainmentMap32.png"></span></td>
<td>Open<br><i>esri_mapping_mapContextMenuContainmentViewButton</i> 
                    <br>Open containment map
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertTo2DButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert To Map<br><i>esri_mapping_mapContextMenuConvertTo2DButton</i> 
                    <br>Convert scene to map
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertTo3DButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert To Scene<br><i>esri_mapping_mapContextMenuConvertTo3DButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertToBasemapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td>
<td>Convert To Basemap<br><i>esri_mapping_mapContextMenuConvertToBasemapButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertToMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td>
<td>Convert To Map<br><i>esri_mapping_mapContextMenuConvertToMapButton</i> 
                    <br>Convert basemap to map
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuGlobe3DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td>
<td>Open Global View<br><i>esri_mapping_mapContextMenuGlobe3DViewButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuMap2DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td>
<td>Open<br><i>esri_mapping_mapContextMenuMap2DViewButton</i> 
                    <br>Open map view
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuNetworkDiagramViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DiagramMap32.png"></span></td>
<td>Open<br><i>esri_mapping_mapContextMenuNetworkDiagramViewButton</i> 
                    <br>Open network diagram
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_mapping_mapContextMenuRemoveButton</i> 
                    <br>Delete project item
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuScene3DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td>
<td>Open Local View<br><i>esri_mapping_mapContextMenuScene3DViewButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapConvertButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert<br><i>esri_mapping_mapConvertButton</i> 
                    <br>Convert map to scene
                    <br>Condition: <i>esri_mapping_MapConvertCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_mapPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_mapping_mapPropertiesButton</i> 
                    <br>Show map properties
                    <br>Condition: <i>esri_mapping_mapSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_midpointSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingMidpoint32.png"></span></td>
<td>Midpoint Snapping<br><i>esri_mapping_midpointSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_moveToKMLNode"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail32.png"></span></td>
<td>Go to camera position<br><i>esri_mapping_moveToKMLNode</i> 
                    <br>Reposition the point of view to the node’s snapshot.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_navigationOptionsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td>
<td>Navigation Options<br><i>esri_mapping_navigationOptionsButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_new2DGroupLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br><i>esri_mapping_new2DGroupLayerButton</i> 
                    <br>New Group Layer in 2D Category
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_new3DGroupLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br><i>esri_mapping_new3DGroupLayerButton</i> 
                    <br>New Group Layer in 3D Category
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newBasemapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapNew32.png"></span></td>
<td>New Basemap<br><i>esri_mapping_newBasemapButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newColor"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>Color<br><i>esri_mapping_newColor</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newColorScheme"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ColorRamp32.png"></span></td>
<td>Color Scheme<br><i>esri_mapping_newColorScheme</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newGroupLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br><i>esri_mapping_newGroupLayerButton</i> 
                    
                    <br>Condition: <i>esri_mapping_CanAddGroupLayerCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newLineSymbol"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td>
<td>Line Symbol<br><i>esri_mapping_newLineSymbol</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td>
<td>New Map<br><i>esri_mapping_newMapButton</i> 
                    <br>Create new map
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newMaplexLabelPlacement"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td>
<td>Maplex Label Placement<br><i>esri_mapping_newMaplexLabelPlacement</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newPointSymbol"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td>
<td>Point Symbol<br><i>esri_mapping_newPointSymbol</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newPolygonSymbol"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td>
<td>Polygon Symbol<br><i>esri_mapping_newPolygonSymbol</i> 
                    <br>Add new polygon symbol to current style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newSceneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobalSceneNew32.png"></span></td>
<td>New Scene<br><i>esri_mapping_newSceneButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newStandardLabelPlacement"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td>
<td>Standard Label Placement<br><i>esri_mapping_newStandardLabelPlacement</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileNew16.png"></span></td>
<td>New Style<br><i>esri_mapping_newStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>New<br><i>esri_mapping_newStyleItemInCurrentClass</i> 
                    <br>Add new style item to current style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_newTextSymbol"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Text Symbol<br><i>esri_mapping_newTextSymbol</i> 
                    <br>Add new text symbol to current style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_nextExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next Extent<br><i>esri_mapping_nextExtentButton</i> 
                    <br>Next extent
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Build Definition Query<br><i>esri_mapping_openDefQueryButton</i> 
                    <br>Build definition query
                    <br>Condition: <i>esri_mapping_queryDefSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Range<br><i>esri_mapping_openRangeDefinitionPageButton</i> 
                    <br>Open range definition properties
                    <br>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_openRasterMosaicRulePageButton</i> 
                    <br>Open raster mosaic properties
                    <br>Condition: <i>esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_openRasterProcessingTemplatesPageButton</i> 
                    <br>Open processing templates properties
                    <br>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Selection Options<br><i>esri_mapping_openSelectionOptionsButton</i> 
                    <br>Open selection options
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_openWebMapFromFileButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td>
<td>Add Web Map<br><i>esri_mapping_openWebMapFromFileButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_panToCandidateLocation"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td>
<td>Pan To<br><i>esri_mapping_panToCandidateLocation</i> 
                    <br>Pan to candidate location
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_panToLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td>
<td>Pan To Selection<br><i>esri_mapping_panToLayerSelectionButton</i> 
                    <br>Pan to layer selection
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_panToSelectedKMLFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td>
<td>Pan to node<br><i>esri_mapping_panToSelectedKMLFeatures</i> 
                    <br>Pans to the selected KML nodes in the TOC.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_panToSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td>
<td>Pan To Selection<br><i>esri_mapping_panToSelectionButton</i> 
                    <br>Pan to selected features
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_pasteLayersIntoGroupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_mapping_pasteLayersIntoGroupButton</i> 
                    <br>Paste layers into group layer in map
                    <br>Condition: <i>esri_mapping_pasteLayersIntoGroupCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_pasteLayersIntoMapButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_mapping_pasteLayersIntoMapButton</i> 
                    <br>Paste layers into map
                    <br>Condition: <i>esri_mapping_pasteLayersIntoMapCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_pasteStyleItemButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_mapping_pasteStyleItemButton</i> 
                    <br>Paste selected style item to current style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_pathFeedbackButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackPath32.png"></span></td>
<td>Path<br><i>esri_mapping_pathFeedbackButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Label Placement Properties<br><i>esri_mapping_placementPropertiesButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_pointSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingPoint32.png"></span></td>
<td>Point Snapping<br><i>esri_mapping_pointSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_prevExtentButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous Extent<br><i>esri_mapping_prevExtentButton</i> 
                    <br>Previous extent
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_projectSettingsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td>
<td>Settings<br><i>esri_mapping_projectSettingsButton</i> 
                    
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Background<br><i>esri_mapping_rasterBackground</i> 
                    <br>Set pixel value for background
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterClearLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear<br><i>esri_mapping_rasterClearLayerSelectionButton</i> 
                    <br>Clear selection of all features
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterLayerSymbologyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br><i>esri_mapping_rasterLayerSymbologyButton</i> 
                    <br>Show symbology doc pane
                    <br>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterMnuViewOneToOne"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageAnalysisZoomOnetoOne32.png"></span></td>
<td>Zoom To Source Resolution<br><i>esri_mapping_rasterMnuViewOneToOne</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterSelectAllLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>All<br><i>esri_mapping_rasterSelectAllLayerSelectionButton</i> 
                    <br>Select all features in layer
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterViewNorthUp"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageNorthUp32.png"></span></td>
<td>North Up<br><i>esri_mapping_rasterViewNorthUp</i> 
                    
                    <br>Condition: <i>esri_mapping_RasterHasSensorModelCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_rasterViewTopUp"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageTopUp32.png"></span></td>
<td>Top Up<br><i>esri_mapping_rasterViewTopUp</i> 
                    
                    <br>Condition: <i>esri_mapping_RasterHasSensorModelCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_refreshKMLLayerButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/KMLFileRefresh32.png"></span></td>
<td>Refresh<br><i>esri_mapping_refreshKMLLayerButton</i> 
                    <br>Refresh the KML layer's contents.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_removeBandCombinationButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_mapping_removeBandCombinationButton</i> 
                    <br>Remove feature from current selection
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_removeSelectedLayersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td>
<td>Remove<br><i>esri_mapping_removeSelectedLayersButton</i> 
                    <br>Remove selected layer from map
                    <br>Condition: <i>esri_mapping_canRemoveSelectedLayersCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_removeSelectedStandaloneTablesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Remove<br><i>esri_mapping_removeSelectedStandaloneTablesButton</i> 
                    <br>Remove selected standalone table
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_reselectPrimaryButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ReselectPrimaryRasters32.png"></span></td>
<td>Deselect overviews<br><i>esri_mapping_reselectPrimaryButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_saveToStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td>
<td>Save to Style<br><i>esri_mapping_saveToStyleButton</i> 
                    <br>Save style item to editable style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_scene3DViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td>
<td>Local<br><i>esri_mapping_scene3DViewButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectAllLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>Select All<br><i>esri_mapping_selectAllLayerSelectionButton</i> 
                    <br>Select all features in layer
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectAllTableRecordsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br><i>esri_mapping_selectAllTableRecordsButton</i> 
                    <br>Select all rows
                    <br>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectContext"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td>
<td>Select Features<br><i>esri_mapping_selectContext</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerDomainsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br><i>esri_mapping_selectedLayerDomainsViewButton</i> 
                    <br>Open domains view for the selected layer.
                    <br>Condition: <i>esri_mapping_selectionSupportsDesignViewDomains</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerFieldsViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td>
<td>Fields<br><i>esri_mapping_selectedLayerFieldsViewButton</i> 
                    <br>Open fields view for the selected layer.
                    <br>Condition: <i>esri_mapping_selectionSupportsDesignView</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerPropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td>
<td>Properties<br><i>esri_mapping_selectedLayerPropertiesButton</i> 
                    <br>Open layer properties
                    <br>Condition: <i>esri_mapping_layerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerSubtypesViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td>
<td>Subtypes<br><i>esri_mapping_selectedLayerSubtypesViewButton</i> 
                    <br>Open subtypes view for the selected layer.
                    <br>Condition: <i>esri_mapping_selectionSupportsDesignViewSubtypes</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerSymbologyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br><i>esri_mapping_selectedLayerSymbologyButton</i> 
                    <br>Open symbology for selected layer
                    <br>Condition: <i>esri_mapping_LayersWithSymbologySelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectedTablePropertiesButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br><i>esri_mapping_selectedTablePropertiesButton</i> 
                    <br>Open standalone table properties
                    <br>Condition: <i>esri_mapping_standaloneTableSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectLasPointsContext"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td>
<td>Select Features<br><i>esri_mapping_selectLasPointsContext</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_selectVisibleRastersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectVisibleRasters32.png"></span></td>
<td>Visible<br><i>esri_mapping_selectVisibleRastersButton</i> 
                    <br>Select all visible features
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_sendBackwardButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_Backward32.png"></span></td>
<td>Send Backward<br><i>esri_mapping_sendBackwardButton</i> 
                    <br>Send layer backward
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_sendToBackButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_To_Back32.png"></span></td>
<td>Send To Back<br><i>esri_mapping_sendToBackButton</i> 
                    <br>Send layer to back
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_SetMapReferenceScale"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale32.png"></span></td>
<td>Set Reference Scale<br><i>esri_mapping_SetMapReferenceScale</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_showBookmarksWindow"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkDockWindow32.png"></span></td>
<td>Manage Bookmarks<br><i>esri_mapping_showBookmarksWindow</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Data Source<br><i>esri_mapping_showDataSourceTOC</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Drawing Order<br><i>esri_mapping_showDrawingOrderTOC</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_showKMLPopup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td>
<td>Show Pop-up<br><i>esri_mapping_showKMLPopup</i> 
                    <br>Shows the pop-up for this KML node.
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Labeling<br><i>esri_mapping_showLabelingTOC</i> 
                    <br>List layers by labeling
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_showLayerSymbologyDockPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br><i>esri_mapping_showLayerSymbologyDockPane</i> 
                    <br>Open symbology doc pane
                    <br>Condition: <i>esri_mapping_EnableDrawingCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_showLocateDockPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Find32.png"></span></td>
<td>Locate<br><i>esri_mapping_showLocateDockPane</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Ortho Mapping<br><i>esri_mapping_showOrthoMappingTOC</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_showProjectDockPane"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td>
<td>Project<br><i>esri_mapping_showProjectDockPane</i> 
                    <br>Show project pane
                    <br>Condition: <i>esri_mapping_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Selection<br><i>esri_mapping_showSelectionTOC</i> 
                    <br>List layers by selection
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Snapping<br><i>esri_mapping_showSnappingTOC</i> 
                    <br>List layers by snapping
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_snappingOnButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowListBySnapping32.png"></span></td>
<td>Snapping<br><i>esri_mapping_snappingOnButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_snappingOnButton2"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingToleranceTool32.png"></span></td>
<td>Use Snapping<br><i>esri_mapping_snappingOnButton2</i> 
                    <br>Enable/Disable snapping
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_snappingOptionsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Snapping Options<br><i>esri_mapping_snappingOptionsButton</i> 
                    <br>Open the Snapping Options dialog
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_steppedAppendTransitionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/AnimSteppedTransition32.png"></span></td>
<td>Stepped<br><i>esri_mapping_steppedAppendTransitionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_styleSortByID"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td>
<td>By ID<br><i>esri_mapping_styleSortByID</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_styleSortByName"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td>
<td>By Name<br><i>esri_mapping_styleSortByName</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_StyleUnreferenceButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Remove<br><i>esri_mapping_StyleUnreferenceButton</i> 
                    <br>Disconnect style from project
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_styleViewIcon"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td>
<td>Icon<br><i>esri_mapping_styleViewIcon</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_styleViewList"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ViewDetails_B_32.png"></span></td>
<td>List<br><i>esri_mapping_styleViewList</i> 
                    <br>View style items in current style
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_switchLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch32.png"></span></td>
<td>Switch Selection<br><i>esri_mapping_switchLayerSelectionButton</i> 
                    
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_switchTableRecordSelection"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Switch<br><i>esri_mapping_switchTableRecordSelection</i> 
                    <br>Switch selected rows
                    <br>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Symbol Layers<br><i>esri_mapping_symbolLayersButton</i> 
                    
                    <br>Condition: <i>esri_mapping_only2DFeatureLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_syncCenterAndScaleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SyncExtent32.png"></span></td>
<td>Center And Scale<br><i>esri_mapping_syncCenterAndScaleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_syncCenterButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SyncCenter32.png"></span></td>
<td>Center<br><i>esri_mapping_syncCenterButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_syncNoCenterButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>None<br><i>esri_mapping_syncNoCenterButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_SyncStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td>
<td>Sync<br><i>esri_mapping_SyncStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_syncTimeButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SyncTime32.png"></span></td>
<td>Time<br><i>esri_mapping_syncTimeButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_tangentSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingTangent32.png"></span></td>
<td>Tangent Snapping<br><i>esri_mapping_tangentSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td></td> 
<td>Text Symbol<br><i>esri_mapping_textSymbolButton</i> 
                    <br>Open label options
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_textSymbolMoreButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More ...<br><i>esri_mapping_textSymbolMoreButton</i> 
                    <br>More text symbol options ...
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Use Service Cache<br><i>esri_mapping_toggleImageServiceViewMode</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Ungroup<br><i>esri_mapping_ungroupSelectedLayerButton</i> 
                    <br>Ungroup group layer
                    <br>Condition: <i>esri_mapping_canUngroupLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_UpgradeStyleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUpgrade16.png"></span></td>
<td>Upgrade<br><i>esri_mapping_UpgradeStyleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_versionViewButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager32.png"></span></td>
<td>Version Manager<br><i>esri_mapping_versionViewButton</i> 
                    <br>Open the version management view for the selected datasource.
                    <br>Condition: <i>esri_mapping_itemSelectedIsVersionableCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_vertexSnappingButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingVertex32.png"></span></td>
<td>Vertex Snapping<br><i>esri_mapping_vertexSnappingButton</i> 
                    
                    <br>Condition: <i>esri_mapping_mapPane</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomFullButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td>
<td>Zoom Full Extent<br><i>esri_mapping_zoomFullButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToCandidateLocation"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric_B_32.png"></span></td>
<td>Zoom To<br><i>esri_mapping_zoomToCandidateLocation</i> 
                    <br>Zoom to candidate location
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToLayerSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td>
<td>Zoom To Selection<br><i>esri_mapping_zoomToLayerSelectionButton</i> 
                    <br>Zoom to layer selection
                    <br>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToMakeVisibleButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomToMakeVisible32.png"></span></td>
<td>Zoom To Make Visible<br><i>esri_mapping_zoomToMakeVisibleButton</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectedKMLFeatures"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/KMLZoomToNode32.png"></span></td>
<td>Zoom to node<br><i>esri_mapping_zoomToSelectedKMLFeatures</i> 
                    <br>Zooms to the selected KML nodes in the TOC.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectedLayersButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomTo32.png"></span></td>
<td>Zoom To Layer<br><i>esri_mapping_zoomToSelectedLayersButton</i> 
                    
                    <br>Condition: <i>esri_mapping_inValidGroupLayerSelectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td>
<td>Zoom To Selection<br><i>esri_mapping_zoomToSelectionButton</i> 
                    <br>Zoom to selected features
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_subtypesview_commitButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br><i>esri_subtypesview_commitButton</i> 
                    <br>Save edits to the current subtypes view.
                    <br>Condition: <i>esri_mapping_subtypesView_hasEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_designButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypeManager32.png"></span></td>
<td>Create/Manage<br><i>esri_subtypeview_designButton</i> 
                    <br>Open the subtype manager dialog.
                    <br>Condition: <i>esri_subtypes_canManageCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_domainsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br><i>esri_subtypeview_domainsButton</i> 
                    <br>Open domains view from the current subtypes view.
                    <br>Condition: <i>esri_mapping_subtypesPane</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editCopyButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_subtypeview_editCopyButton</i> 
                    <br>Copy the selected subtype domain or default value to the clipboard.
                    <br>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editCutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_subtypeview_editCutButton</i> 
                    <br>Cut the selected subtype domain or default value to the clipboard.
                    <br>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editDeleteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br><i>esri_subtypeview_editDeleteButton</i> 
                    <br>Delete the selected subtype domain or default value.
                    <br>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editPasteButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br><i>esri_subtypeview_editPasteButton</i> 
                    <br>Paste the copied subtype domain or default value from the clipboard.
                    <br>Condition: <i>esri_mapping_subtypesView_copiedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editRedo"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td>
<td>Redo<br><i>esri_subtypeview_editRedo</i> 
                    <br>Redo the most recently undone subtype edit.
                    <br>Condition: <i>esri_mapping_subtypesView_redoCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_editUndo"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Undo<br><i>esri_subtypeview_editUndo</i> 
                    <br>Undo the most recent subtype edit.
                    <br>Condition: <i>esri_mapping_subtypesView_undoCondition</i></td > 
</tr>
<tr>
<td><span title="esri_subtypeview_fieldsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td>
<td>Fields<br><i>esri_subtypeview_fieldsButton</i> 
                    <br>Open fields view from the current subtypes view.
                    <br>Condition: <i>esri_mapping_subtypesPane</i></td > 
</tr>
<tr>
<td><span title="esri_versionview_ChangeToSelectedVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChange32.png"></span></td>
<td>Change to Selected Version<br><i>esri_versionview_ChangeToSelectedVersionButton</i> 
                    <br>Changes the version that the current datasource to the selected version.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_versionview_commitButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br><i>esri_versionview_commitButton</i> 
                    <br>Save edits in the current versions view.
                    <br>Condition: <i>esri_license_hasStandardLicenseAndVersionsHaveEditsCondition</i></td > 
</tr>
<tr>
<td><span title="esri_versionview_deleteVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br><i>esri_versionview_deleteVersionButton</i> 
                    <br>Delete selected version
                    <br>Condition: <i>esri_mapping_versionsView_versionSelectedHasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_versionview_newVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td>
<td>New Version<br><i>esri_versionview_newVersionButton</i> 
                    <br>Creates a new version in the current versions view.
                    <br>Condition: <i>esri_license_hasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_versionview_reconcileVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcilePost32.png"></span></td>
<td>Reconcile/Post<br><i>esri_versionview_reconcileVersionButton</i> 
                    <br>Reconcile the selected versions from the current version view.
                    <br>Condition: <i>esri_license_hasStandardLicenseCondition</i></td > 
</tr>
<tr>
<td><span title="esri_versionview_refreshVersionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td>
<td>Refresh Versions<br><i>esri_versionview_refreshVersionButton</i> 
                    <br>Refreshes the list of versions from the source in the current versions view.
                    <i></i></td > 
</tr>
</table>
<h4><a id="taskassistant">TaskAssistant</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_tasks_Copy"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br><i>esri_tasks_Copy</i> 
                    <br>Copy a task group, task or step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_Cut"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br><i>esri_tasks_Cut</i> 
                    <br>Cut a task group, task or step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_Delete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_tasks_Delete</i> 
                    <br>Delete a task group, task or step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_Designer"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td>
<td>Edit In Designer<br><i>esri_tasks_Designer</i> 
                    <br>Edit the loaded task item.
                    <br>Condition: <i>esri_tasks_IsTaskFileLoadedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_EditProjectTaskItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td>
<td>Edit In Designer<br><i>esri_tasks_EditProjectTaskItem</i> 
                    <br>Edit the task item.
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Exit Designer<br><i>esri_tasks_ExitDesigner</i> 
                    
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_ImportOpenTaskFile"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import And Open<br><i>esri_tasks_ImportOpenTaskFile</i> 
                    <br>esri Task file
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_ImportTaskFile"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import And Open...<br><i>esri_tasks_ImportTaskFile</i> 
                    <br>Browse to an esri Task File
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Editable<br><i>esri_tasks_LayerContentsEditable</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Labelled<br><i>esri_tasks_LayerContentsLabelled</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Selectable<br><i>esri_tasks_LayerContentsSelectable</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Selected<br><i>esri_tasks_LayerContentsSelected</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Snappable<br><i>esri_tasks_LayerContentsSnappable</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Visible<br><i>esri_tasks_LayerContentsVisible</i> 
                    <br>Tasks
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Move to Next Step<br><i>esri_tasks_MoveToNextStep</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewPalette"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewPalette16.png"></span></td>
<td>Create Palette<br><i>esri_tasks_NewPalette</i> 
                    <br>Create a new Palette
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewPaletteStep"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStepInPalette16.png"></span></td>
<td>Step in Palette<br><i>esri_tasks_NewPaletteStep</i> 
                    <br>Create a new Step in Palette
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewProjectTaskItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItemNew16.png"></span></td>
<td>New Task Item<br><i>esri_tasks_NewProjectTaskItem</i> 
                    
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewStep"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStep16.png"></span></td>
<td>Step<br><i>esri_tasks_NewStep</i> 
                    <br>Create a new Step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewTask"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewTask16.png"></span></td>
<td>Task<br><i>esri_tasks_NewTask</i> 
                    <br>Create a new Task
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_NewTaskGroup"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskGroupNew16.png"></span></td>
<td>Task Group<br><i>esri_tasks_NewTaskGroup</i> 
                    <br>Create a new Task Group
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Open<br><i>esri_tasks_OpenItem</i> 
                    <br>Open a task or task group.
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_OpenProjectTaskItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItem16.png"></span></td>
<td>Open<br><i>esri_tasks_OpenProjectTaskItem</i> 
                    <br>Open a task item.
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_Paste"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br><i>esri_tasks_Paste</i> 
                    <br>Copy a task group, task or step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_ProjectTaskFileProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_tasks_ProjectTaskFileProperties</i> 
                    <br>View the properties of the esri Task File.
                    <br>Condition: <i>esri_tasks_openProjectCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_ProjectTaskItemProperties"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br><i>esri_tasks_ProjectTaskItemProperties</i> 
                    <br>View the properties of the task item.
                    <br>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_RemoveProjectTaskItem"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br><i>esri_tasks_RemoveProjectTaskItem</i> 
                    <br>Delete the task item.
                    <br>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Rename<br><i>esri_tasks_Rename</i> 
                    <br>Rename a task group, task or step
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Run Step<br><i>esri_tasks_RunStep</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_tasks_SaveAsTaskFile"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskFile32.png"></span></td>
<td>Task File<br><i>esri_tasks_SaveAsTaskFile</i> 
                    <br>Save as Task File
                    <br>Condition: <i>esri_tasks_IsTaskFileLoadedExecuteOnlyCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Save As...<br><i>esri_tasks_SendProjectTaskItemToFile</i> 
                    <br>Export the task item to a file on disk.
                    <br>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td > 
</tr>
<tr>
<td></td> 
<td>Email<br><i>esri_tasks_SendProjectTaskItemToMail</i> 
                    <br>Export the task item to email.
                    <br>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td > 
</tr>
<tr>
<td><span title="esri_tasks_ShowTasks"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/TaskAssistant32.png"></span></td>
<td>Tasks<br><i>esri_tasks_ShowTasks</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Skip Step<br><i>esri_tasks_SkipStep</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Check For Updates<br><i>esri_tasks_UpdateProjectTaskItem</i> 
                    
                    <br>Condition: <i>esri_tasks_disabledCondition</i></td > 
</tr>
</table>
<h4><a id="workflow">Workflow</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Workflow Manager<br><i>esri_workflow_addTaskFileContextMenuButton</i> 
                    
                    <br>Condition: <i>esri_workflow_canAddTaskFileCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_assignToCurrentUser"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/UserArrow32.png"></span></td>
<td>Current User<br><i>esri_workflow_assignToCurrentUser</i> 
                    
                    <br>Condition: <i>esri_workflow_assignJobToSelfCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_bringJobOnlineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td>
<td>Bring Online<br><i>esri_workflow_bringJobOnlineButton</i> 
                    <br>Bring Job Online
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_bringJobsOnlineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td>
<td>Bring Online<br><i>esri_workflow_bringJobsOnlineButton</i> 
                    <br>Bring Multiple Jobs Online
                    <br>Condition: <i>esri_workflow_onlineCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_canvas_fitToWindowButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td>
<td>Fit To Window<br><i>esri_workflow_canvas_fitToWindowButton</i> 
                    <br>Fit Workflow Diagram To Window
                    <br>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_canvas_panButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td>
<td>Pan<br><i>esri_workflow_canvas_panButton</i> 
                    <br>Pan Workflow Diagram
                    <br>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomInButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Zoom in<br><i>esri_workflow_canvas_zoomInButton</i> 
                    <br>Zoom In Workflow Diagram
                    <br>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomOutButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Zoom out<br><i>esri_workflow_canvas_zoomOutButton</i> 
                    <br>Zoom Out Workflow Diagram
                    <br>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomToCurStepButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Zoom-to-current-step-32.png"></span></td>
<td>Zoom to Current Step<br><i>esri_workflow_canvas_zoomToCurStepButton</i> 
                    <br>Zoom Workflow Diagram To Current Step
                    <br>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_clearAOI"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear LOI<br><i>esri_workflow_clearAOI</i> 
                    <br>Clear Jobs Location of Interest
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_closeJobButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobClose32.png"></span></td>
<td>Close<br><i>esri_workflow_closeJobButton</i> 
                    <br>Close Job
                    <br>Condition: <i>esri_workflow_CloseJobEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_createAttachment"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClipNew32.png"></span></td>
<td>New Attachment...<br><i>esri_workflow_createAttachment</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_createJobContextMenuFavorite"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd32.png"></span></td>
<td>Add to Favorites<br><i>esri_workflow_createJobContextMenuFavorite</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_createJobContextMenuUnfavorite"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove32.png"></span></td>
<td>Remove from Favorites<br><i>esri_workflow_createJobContextMenuUnfavorite</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Advanced...<br><i>esri_workflow_createJobsGP</i> 
                    <br>Create Workflow Manager Jobs Advanced
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_defineAOIClose"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCancel32.png"></span></td>
<td>Cancel<br><i>esri_workflow_defineAOIClose</i> 
                    <br>Cancel Defining Job Location of Interest
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_defineAOISaveAndClose"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply32.png"></span></td>
<td>Save and Close<br><i>esri_workflow_defineAOISaveAndClose</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_deleteJobsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJob32.png"></span></td>
<td>Delete Jobs<br><i>esri_workflow_deleteJobsButton</i> 
                    <br>Delete Multiple Jobs
                    <br>Condition: <i>esri_workflow_DeleteJobsEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_deleteMapsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobMap32.png"></span></td>
<td>Delete Map<br><i>esri_workflow_deleteMapsButton</i> 
                    <br>Delete Multiple Job Maps
                    <br>Condition: <i>esri_workflow_workflowDeleteMXDUserPrivilegeCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_deleteVersionsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobVersion32.png"></span></td>
<td>Delete Version<br><i>esri_workflow_deleteVersionsButton</i> 
                    <br>Delete Multiple Job Versions
                    <br>Condition: <i>esri_workflow_DeleteVersionEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_executionExecute"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Execute Step<br><i>esri_workflow_executionExecute</i> 
                    <br>Execute Job Step
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_executionMarkAsComplete"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Mark Step Complete<br><i>esri_workflow_executionMarkAsComplete</i> 
                    <br>Mark Job Step Complete
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_exportCSVButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export to CSV<br><i>esri_workflow_exportCSVButton</i> 
                    
                    <br>Condition: <i>esri_workflow_ExportCSVEnabledCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_exportJobButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Job<br><i>esri_workflow_exportJobButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_exportQueryResultsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Query<br><i>esri_workflow_exportQueryResultsButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_exportReportButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Report<br><i>esri_workflow_exportReportButton</i> 
                    <br>Export Job Report
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobContextMenuBringOnlineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline16.png"></span></td>
<td>Bring Online<br><i>esri_workflow_jobContextMenuBringOnlineButton</i> 
                    <br>Bring Selected Job Online - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobContextMenuOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Job16.png"></span></td>
<td>Open<br><i>esri_workflow_jobContextMenuOpenButton</i> 
                    <br>Open Selected Job - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobContextMenuRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_workflow_jobContextMenuRemoveButton</i> 
                    <br>Remove Selected Job - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobContextMenuTakeOfflineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline16.png"></span></td>
<td>Take Offline<br><i>esri_workflow_jobContextMenuTakeOfflineButton</i> 
                    <br>Take Selected Job Offline - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobDependentOnRelationshipButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Dependent On<br><i>esri_workflow_jobDependentOnRelationshipButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobDependentToRelationshipButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Dependent To<br><i>esri_workflow_jobDependentToRelationshipButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobModifyAOI"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExtent32.png"></span></td>
<td>LOI<br><i>esri_workflow_jobModifyAOI</i> 
                    
                    <br>Condition: <i>esri_workflow_workflowManageAOICondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobParentChildRelationshipButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Parent Child Relationship<br><i>esri_workflow_jobParentChildRelationshipButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_jobRefresh"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td>
<td>Refresh<br><i>esri_workflow_jobRefresh</i> 
                    <br>Refresh Job
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_manageAttachments"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td>
<td>Manage Attachments<br><i>esri_workflow_manageAttachments</i> 
                    
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_openJobPropertiesDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/Job32.png"></span></td>
<td>Job Properties<br><i>esri_workflow_openJobPropertiesDockPaneButton</i> 
                    <br>Open Job Properties pane
                    <br>Condition: <i>esri_workflow_workflowPane</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_openWorkerDockPaneButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowPane32.png"></span></td>
<td>Workflow Pane<br><i>esri_workflow_openWorkerDockPaneButton</i> 
                    <br>Open Workflow pane
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_subscribeToNotificationsButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/EmailUser32.png"></span></td>
<td>Subscribe<br><i>esri_workflow_subscribeToNotificationsButton</i> 
                    
                    <br>Condition: <i>esri_workflow_unimplementedCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_takeJobOfflineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td>
<td>Take Offline<br><i>esri_workflow_takeJobOfflineButton</i> 
                    <br>Take Job Offline
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_takeJobsOfflineButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td>
<td>Take Offline<br><i>esri_workflow_takeJobsOfflineButton</i> 
                    <br>Take Multiple Jobs Offline
                    <br>Condition: <i>esri_workflow_onlineCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td>
<td>Add Workflow Connection<br><i>esri_workflow_workflowConnectionButton</i> 
                    <br>Insert Connection
                    <br>Condition: <i>esri_workflow_canAddWorkflowConnectionCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuAddUserToGroupButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td>
<td>Update Users and Groups<br><i>esri_workflow_workflowConnectionContextMenuAddUserToGroupButton</i> 
                    <br>Add User to Workflow Groups - Context Menu
                    <br>Condition: <i>esri_workflow_workflowConnectionOnlineAndAdminUserCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td>
<td>Add Workflow Connection<br><i>esri_workflow_workflowConnectionContextMenuButton</i> 
                    <br>Add Workflow Connection - Context Menu
                    <br>Condition: <i>esri_workflow_canAddWorkflowConnectionCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuOpenButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnection16.png"></span></td>
<td>Open Workflow Connection<br><i>esri_workflow_workflowConnectionContextMenuOpenButton</i> 
                    <br>Open Selected Workflow Connection - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuRemoveButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br><i>esri_workflow_workflowConnectionContextMenuRemoveButton</i> 
                    <br>Remove Selected Workflow Connection - Context Menu
                    <br>Condition: <i>esri_worklflow_jobNotExecutingCondition</i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuCheckButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Mark Step Complete<br><i>esri_workflow_workflowDiagramContextMenuCheckButton</i> 
                    <br>Mark Selected Step Complete - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuOpenStepHelp"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/HelpSystemBlue16.png"></span></td>
<td>Open Step Help<br><i>esri_workflow_workflowDiagramContextMenuOpenStepHelp</i> 
                    <br>Open Step Help For Selected Step - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuRunButton"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun16.png"></span></td>
<td>Execute Step<br><i>esri_workflow_workflowDiagramContextMenuRunButton</i> 
                    <br>Executed Selected Step - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td></td> 
<td>Set as Current Step<br><i>esri_workflow_workflowDiagramContextMenuSetCurrentButton</i> 
                    <br>Set Selected Step as Current Step - Context Menu
                    <i></i></td > 
</tr>
<tr>
<td><span title="esri_workflow_workflowView"><img src="http://ArcGIS.github.io/arcgis-pro-sdk/images/DAMLControl/WorkFlowConnection32.png"></span></td>
<td>Workflow View<br><i>esri_workflow_workflowView</i> 
                    <br>Open Workflow View
                    <i></i></td > 
</tr>
</table>

