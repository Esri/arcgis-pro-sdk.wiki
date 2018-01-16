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

<br/><h4><a id="catalog">Catalog</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_addFavoriteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td>
<td>Add To Favorites<br/><i>esri_addFavoriteButton</i><br/>            Add the item to project favorites. Project favorites saves a reference to the existing item. If the item is not in a location that is accessible from other machines, it won't be available when using a different computer.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Add Global IDs<br/><i>esri_AddGlobalIDButton</i><br/>            Adds global IDs to the geodatabase.<br/>Condition: <i>esri_projectItem_canAddGlobalIDCondition</i></td>
</tr>
<tr>
<td><span title="esri_addProjectItemToNewProjectsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStar16.png"></span></td>
<td>Add To New Projects<br/><i>esri_addProjectItemToNewProjectsButton</i><br/>            Add the item to project favorites and to all new projects. Project favorites saves a reference to the existing item. When a new project is create, a reference to the item is automatically added.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Compress<br/><i>esri_CompressFileGdbButton</i><br/>            Compress this data.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Compress<br/><i>esri_CompressFileGdbItemButton</i><br/>            Compress this data.<br/>Condition: <i>esri_projectItem_SelectedItemIsNotCompressedCondition</i></td>
</tr>
<tr>
<td><span title="esri_DatabasePropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_DatabasePropertiesButton</i><br/>            Displays properties of database.<i></i></td>
</tr>
<tr>
<td><span title="esri_DeleteItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_DeleteItem</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Disable Archiving<br/><i>esri_DisableArchivingButton</i><br/>            Disable archiving on the data.<br/>Condition: <i>esri_projectItem_SelectedItemIsArchiveEnabledCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Disable Editor Tracking<br/><i>esri_DisableEditorTrackingButton</i><br/>            Disable editor tracking on the data.<br/>Condition: <i>esri_projectItem_SelectedItemIsEditorTrackingEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_DomainsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td>
<td>Domains<br/><i>esri_DomainsViewButton</i><br/>            Edit domains.<br/>Condition: <i>esri_projectItem_openDomainsCondition</i></td>
</tr>
<tr>
<td><span title="esri_EGDBRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_EGDBRemoveButton</i><br/>            Delete the database connection file from your file system. The project's reference to the database connection file is removed from the project.<br/>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Enable Archiving<br/><i>esri_EnableArchivingButton</i><br/>            Enable archiving on the data. Only the data owner can register it as versioned.<br/>Condition: <i>esri_projectItem_SelectedItemIsNotArchiveEnabledCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Enable Editor Tracking<br/><i>esri_EnableEditorTrackingButton</i><br/>            Enable editor tracking on the data.<br/>Condition: <i>esri_projectItem_SelectedItemIsNotEditorTrackingEnabledCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Add To New Projects<br/><i>esri_favoriteItemAddToNewProjectsButton</i><br/>            Add a favorite item to all new projects. When a new project is created, a reference to the item is automatically added.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_favoriteItemAddToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add To Project<br/><i>esri_favoriteItemAddToProjectButton</i><br/>            Add a favorite item to the current project. The project saves a reference to the existing item.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Add To New Projects<br/><i>esri_favoriteItemRemoveFromNewProjectButton</i><br/>            The favorite item will no longer be added to all new projects. The item is not removed from project favorites or previously created projects.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_FieldsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td>
<td>Fields<br/><i>esri_FieldsViewButton</i><br/>            Edit fields.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_FileGDBPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_FileGDBPropertiesButton</i><br/>            Displays properties of file geodatabase.<i></i></td>
</tr>
<tr>
<td><span title="esri_folderConnectionAddButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd16.png"></span></td>
<td>Add Folder Connection<br/><i>esri_folderConnectionAddButton</i><br/>            Connect to an existing folder on the local computer or a shared folder on the network. Add the connection to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_folderConnectionMakeDefaultButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br/><i>esri_folderConnectionMakeDefaultButton</i><br/>            Make this folder connection the home folder for the project that is currently open.<br/>Condition: <i>esri_projectItem_DefaultFolderSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_folderConnectionRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_folderConnectionRemoveButton</i><br/>            Remove the folder connection from the project.<br/>Condition: <i>esri_projectItem_DefaultFolderSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBAddParcelTypeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Parcel Type<br/><i>esri_GDBAddParcelTypeButton</i><br/>            Add a parcel type to a parcel fabric.<br/>Condition: <i>esri_license_HasStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBAlterDiagramTemplate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Alter Diagram Template<br/><i>esri_GDBAlterDiagramTemplate</i><br/>            Edit the name or properties of a diagram template.<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBCopy"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_GDBCopy</i><br/>            Copy the highlighted item(s) to the clipboard.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateAddressLocatorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Locator<br/><i>esri_GDBCreateAddressLocatorButton</i><br/>            Create a new locator in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateAnnotationFeatureClassButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassAnnotation16.png"></span></td>
<td>Annotation Feature Class<br/><i>esri_GDBCreateAnnotationFeatureClassButton</i><br/>            Create a new annotation feature class in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateCompositeAddressLocatorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericNewSparkleLarge16.png"></span></td>
<td>Composite Locator<br/><i>esri_GDBCreateCompositeAddressLocatorButton</i><br/>            Create a new composite locator in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateDatabaseViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassEmpty16.png"></span></td>
<td>View<br/><i>esri_GDBCreateDatabaseViewButton</i><br/>            Create a new database view.<br/>Condition: <i>esri_projectItem_EnterpriseGeodatabaseAndStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateFeatureClassButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureClassPolygon16.png"></span></td>
<td>Feature Class<br/><i>esri_GDBCreateFeatureClassButton</i><br/>            Create a new feature class in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateFeatureDatasetButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseFeatureDataset16.png"></span></td>
<td>Feature Dataset<br/><i>esri_GDBCreateFeatureDatasetButton</i><br/>            Create a new feature dataset in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateMosaicDatasetButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseMosaicDataset16.png"></span></td>
<td>Mosaic Dataset<br/><i>esri_GDBCreateMosaicDatasetButton</i><br/>            Create a new mosaic dataset in the geodatabase.<br/>Condition: <i>esri_license_HasStandardLicenseAndNotNonGDBItemCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateNewFileGeodatabaseButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br/><i>esri_GDBCreateNewFileGeodatabaseButton</i><br/>            Create a new file geodatabase. Add a new file geodatabase in the folder connections.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateNewPythonToolboxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew16.png"></span></td>
<td>Python Toolbox<br/><i>esri_GDBCreateNewPythonToolboxButton</i><br/>            Create a new Python geoprocessing toolbox. A Python toolbox only contains Python script tools.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateNewToolboxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>Toolbox<br/><i>esri_GDBCreateNewToolboxButton</i><br/>            Create a new geoprocessing toolbox.<br/>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateParcelFabricButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Parcel Fabric<br/><i>esri_GDBCreateParcelFabricButton</i><br/>            Create a new parcel fabric in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateRasterDatasetButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRasterGrid16.png"></span></td>
<td>Raster Dataset<br/><i>esri_GDBCreateRasterDatasetButton</i><br/>            Create a new raster dataset in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorEnterpriseGDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateRelationshipClassButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationship16.png"></span></td>
<td>Relationship Class<br/><i>esri_GDBCreateRelationshipClassButton</i><br/>            Create a new relationship in the geodatabase.<br/>Condition: <i>esri_license_HasStandardLicenseAndNotNonGDBItemCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTable16.png"></span></td>
<td>Table<br/><i>esri_GDBCreateTableButton</i><br/>            Create a new table in the geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBCreateTopologyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseTopology16.png"></span></td>
<td>Topology<br/><i>esri_GDBCreateTopologyButton</i><br/>            Create topology from feature dataset.<br/>Condition: <i>esri_projectItem_SelectedItemIsNotVersionedCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBDatabaseConnectionPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Connection Properties<br/><i>esri_GDBDatabaseConnectionPropertiesButton</i><br/>            Display and change the properties used to connect to database.<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBDeleteDiagramTemplate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete Diagram Template<br/><i>esri_GDBDeleteDiagramTemplate</i><br/>            Delete a diagram template from the diagram dataset.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class(es) To CAD...<br/><i>esri_GDBFeatureClassesExportToCADButton</i><br/>            Convert one or more feature classes into a CAD file.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class(es) To Geodatabase...<br/><i>esri_GDBFeatureClassesExportToGeodatabaseButton</i><br/>            Convert one or more feature classes into a geodatabase.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class(es) To Shapefile(s)...<br/><i>esri_GDBFeatureClassesExportToShapefileButton</i><br/>            Convert one or more feature classes into shapefile or shapefiles.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class(es) To XML Workspace Document...<br/><i>esri_GDBFeatureClassesExportToXMLWorkspaceDocumentsButton</i><br/>            Export data from one or more feature classes into an XML document.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class To Feature Class...<br/><i>esri_GDBFeatureClassExportToFeatureClassButton</i><br/>            Convert this feature class or shapefile into a feature class.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class To Shapefile...<br/><i>esri_GDBFeatureClassExportToShapefileButton</i><br/>            Convert feature class into shapefile.<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBGeoDatabaseConnectionPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseProperties16.png"></span></td>
<td>Geodatabase Connection Properties<br/><i>esri_GDBGeoDatabaseConnectionPropertiesButton</i><br/>            Displays Geodatabase connection properties.<br/>Condition: <i>esri_projectItem_geoDatabaseConnectionCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Geodatabase To XML Workspace Document...<br/><i>esri_GDBGeodatabaseExportToXMLWorkspaceDocumentsButton</i><br/>            Export data from this geodatabase into an XML document.<br/>Condition: <i>esri_projectItem_geoDatabaseCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class...<br/><i>esri_GDBImportFeatureClassButton</i><br/>            Import a new feature class into this geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Feature Class(es)...<br/><i>esri_GDBImportFeatureClassesButton</i><br/>            Import multiple feature classes into this geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Table...<br/><i>esri_GDBImportTableButton</i><br/>            Import a table into this geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Table(s)...<br/><i>esri_GDBImportTablesButton</i><br/>            Import multiple tables into this geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td></td> 
<td>XML Workspace Document...<br/><i>esri_GDBImportXMLWorkspaceDocumentsButton</i><br/>            Import data from an XML file into this geodatabase.<br/>Condition: <i>esri_projectItem_IsLocalGDBorDBorEnterpriseGDBorDBWithStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBMakeDefaultButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br/><i>esri_GDBMakeDefaultButton</i><br/>            Make this geodatabase the default geodatabase for the project that is currently open.<br/>Condition: <i>esri_projectItem_geoDatabaseMakeDefaultCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBNewDiagramTemplate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Diagram Template<br/><i>esri_GDBNewDiagramTemplate</i><br/>            Add a new diagram template to the diagram dataset.<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToDatabase"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br/><i>esri_GDBPasteSpecialToDatabase</i><br/>            Paste the copied item(s) with an option to change the target item name(s) and configuration keyword.<br/>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToFeatureDataset"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br/><i>esri_GDBPasteSpecialToFeatureDataset</i><br/>            Paste the copied item(s) with an option to change the target item name(s) and configuration keyword.<br/>Condition: <i>esri_project_canPasteToFeatureDatasetCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteSpecialToWorkspace"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste Special<br/><i>esri_GDBPasteSpecialToWorkspace</i><br/>            Paste the copied file geodatabase.<br/>Condition: <i>esri_project_canPasteToDatabaseCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteToDatabase"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_GDBPasteToDatabase</i><br/>            Paste the copied item(s).<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteToFeatureDataset"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_GDBPasteToFeatureDataset</i><br/>            Paste the copied item(s).<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteToFolder"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_GDBPasteToFolder</i><br/>            Paste the copied item to folder.<br/>Condition: <i>esri_project_canPasteToFolderCondition</i></td>
</tr>
<tr>
<td><span title="esri_GDBPasteToWorkspace"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_GDBPasteToWorkspace</i><br/>            Paste the copied file geodatabase.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Raster To XML Workspace Document...<br/><i>esri_GDBRasterDatasetExportToXMLWorkspaceDocumentsButton</i><br/>            Export data from this table into an XML document.<i></i></td>
</tr>
<tr>
<td><span title="esri_GDBRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_GDBRemoveButton</i><br/>            Remove the item from the project. The project's reference to the file geodatabase or database connection file is removed. The file geodatabase or database connection file is not deleted.<br/>Condition: <i>esri_projectItem_DefaultGDBIsNotSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Shapefile(s) To CAD...<br/><i>esri_GDBShapeExportToCADButton</i><br/>            Convert one or more shapefiles into a CAD file.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Table To dBASE...<br/><i>esri_GDBTableExportTodBASEButton</i><br/>            Convert this table into a dBASE file.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Table To Table...<br/><i>esri_GDBTableExportToTableButton</i><br/>            Converts this table to a dBASE or geodatabase table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Table To XML Workspace Document...<br/><i>esri_GDBTableExportToXMLWorkspaceDocumentsButton</i><br/>            Export data from this table into an XML document.<br/>Condition: <i>esri_projectItem_SelectedTableIsRegisteredWithGDB</i></td>
</tr>
<tr>
<td></td> 
<td>Table(s) To dBASE...<br/><i>esri_GDBTablesExportTodBASEButton</i><br/>            Convert one or more tables into dBASE files.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Table(s) To Geodatabase...<br/><i>esri_GDBTablesExportToGeodatabaseButton</i><br/>            Converts one or more tables to geodatabase tables in an output geodatabase.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Table(s) To Geodatabase...<br/><i>esri_GDBTablesExportToGeodatabaseButton</i><br/>            Convert one or more tables to a geodatabase table.<i></i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_addFolderConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAdd32.png"></span></td>
<td>Add Folder<br/><i>esri_geodatabase_addFolderConnectionButton</i><br/>            Connect to an existing folder on the local computer or a shared folder on the network. Add the connection to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_addFolderConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FolderConnectionAddFavorites32.png"></span></td>
<td>Add Folder<br/><i>esri_geodatabase_addFolderConnectionToFavoritesButton</i><br/>            Connect to an existing folder on the local computer or a shared folder on the network. Add the connection to project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_addLocatorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocatorAdd32.png"></span></td>
<td>Add Locator<br/><i>esri_geodatabase_addLocatorButton</i><br/>            Add an existing locator to the project. The project saves a reference to the locator.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_databaseConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>New Database Connection<br/><i>esri_geodatabase_databaseConnectionButton</i><br/>            Connect to a database such as an enterprise geodatabase. Add the connection to the project.A new database connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_databaseConnectionButton_contextMenu"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>New Database Connection<br/><i>esri_geodatabase_databaseConnectionButton_contextMenu</i><br/>            Connect to a database such as an enterprise geodatabase. Add the connection to the project.A new database connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_databaseConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionNew32.png"></span></td>
<td>New Database Connection<br/><i>esri_geodatabase_databaseConnectionToFavoritesButton</i><br/>            Connect to a database such as an enterprise geodatabase. Add the connection to project favorites.A new database connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_existingGeoDatabaseButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Add Database<br/><i>esri_geodatabase_existingGeoDatabaseButton</i><br/>            Add an existing file geodatabase or database connection file to the project. The project saves a reference to the file geodatabase or the connection file.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_existingGeoDatabaseToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAddFavorites32.png"></span></td>
<td>Add Database<br/><i>esri_geodatabase_existingGeoDatabaseToFavoritesButton</i><br/>            Add an existing file geodatabase or database connection file to project favorites. Project favorites saves a reference to the file geodatabase or the connection file.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br/><i>esri_geodatabase_newGeoDatabaseButton</i><br/>            Create a new file geodatabase on a local or network computer. Add the new geodatabase to the project. The project saves a reference to the file geodatabase.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_newGeoDatabaseButton_contextMenu"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br/><i>esri_geodatabase_newGeoDatabaseButton_contextMenu</i><br/>            Create a new file geodatabase on a local or network computer. Add the new geodatabase to the project. The project saves a reference to the file geodatabase.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_geodatabase_newGeoDatabaseToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseNew32.png"></span></td>
<td>New File Geodatabase<br/><i>esri_geodatabase_newGeoDatabaseToFavoritesButton</i><br/>            Create a new file geodatabase in your roaming profile or a shared location on the network. Add the new geodatabase to project favorites. Project favorites saves a reference to the file geodatabase.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Add To Project<br/><i>esri_geoprocessing_addPortalPackageToProject</i><br/>            Add geoprocessing package to the current project. <i></i></td>
</tr>
<tr>
<td></td> 
<td>Open tool<br/><i>esri_geoprocessing_openSubTool</i><i></i></td>
</tr>
<tr>
<td><span title="esri_itemInfoAddPackageToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br/><i>esri_itemInfoAddPackageToProjectButton</i><br/>            Unpack a locator package and add the locator to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_itemInfoAddToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br/><i>esri_itemInfoAddToProjectButton</i><br/>            Add the locator or geocode service to a project. The project saves a reference to the locator. The added locators can be found in the Locators folder on the Project pane.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_itemInfoRefreshButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Refresh<br/><i>esri_itemInfoRefreshButton</i><br/>Update the contents list to include any items that were recently added to this location.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_layoutItemPAGXImportOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br/><i>esri_layoutItemPAGXImportOpenButton</i><br/>            The layout and associated maps stored in the layout file will be added to the project. Only a view of the layout will open.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_locatorsConnectionRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_locatorsConnectionRemoveButton</i><br/>            Remove the locator from the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapItemMAPXImportOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br/><i>esri_mapItemMAPXImportOpenButton</i><br/>            A map stored in an ArcGIS Pro map file is added to the project and opened. A copy of the map is added to the project. Future changes to the map file are not reflected in the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapItemMxdImportOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Import And Open<br/><i>esri_mapItemMxdImportOpenButton</i><br/>            Import an existing ArcMap, ArcGlobe, or ArcScene document or a map service definition file to the project.The original data frames and layout are converted to the ArcGIS Pro map and layout format and added to the project. Future changes to the original document are not reflected in the project. One of the new maps or the layout is opened in a view.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_AddOnlineStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br/><i>esri_mapping_AddOnlineStyleButton</i><br/>Add style to project<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_AGSUserConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td>
<td>New ArcGIS Server<br/><i>esri_mapping_AGSUserConnectionButton</i><br/>            Connect to ArcGIS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_AGSUserConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew32.png"></span></td>
<td>New ArcGIS Server<br/><i>esri_mapping_AGSUserConnectionToFavoritesButton</i><br/>            Connect to ArcGIS Server as a user. Add the connection to project favorites.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_annotationFeatureClassProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnnotationFeatureClassProperties16.png"></span></td>
<td>Annotation Feature Class Properties<br/><i>esri_mapping_annotationFeatureClassProperties</i><br/>            Show annotation feature class properties.<br/>Condition: <i>esri_project_annotationFeatureClassSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_compositeLocatorProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br/><i>esri_mapping_compositeLocatorProperties</i><br/>            Displays the properties of the selected locator.<br/>Condition: <i>esri_license_HasStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_LocatorProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br/><i>esri_mapping_LocatorProperties</i><br/>            Displays the properties of the selected locator.<br/>Condition: <i>esri_license_HasStandardLicenseCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_portalLocatorProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br/><i>esri_mapping_portalLocatorProperties</i><br/>            Locator properties are not currently supported for portal locators.<br/>Condition: <i>esri_geodatabase_dummyConditionWhichIsAlwaysFalse</i></td>
</tr>
<tr>
<td><span title="esri_mapping_serverLocatorProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Locator Properties<br/><i>esri_mapping_serverLocatorProperties</i><br/>            Locator properties are not currently supported for server locators.<br/>Condition: <i>esri_geodatabase_dummyConditionWhichIsAlwaysFalse</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WCSConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td>
<td>New WCS Server<br/><i>esri_mapping_WCSConnectionButton</i><br/>            Connect to a WCS server. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WCSConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew32.png"></span></td>
<td>New WCS Server<br/><i>esri_mapping_WCSConnectionToFavoritesButton</i><br/>            Connect to a WCS server. Add the connection to project favorites.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WFSConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td>
<td>New WFS Server<br/><i>esri_mapping_WFSConnectionButton</i><br/>            Connect to a WFS server. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WFSConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew32.png"></span></td>
<td>New WFS Server<br/><i>esri_mapping_WFSConnectionToFavoritesButton</i><br/>            Connect to a WFS server. Add the connection to project favorites.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WMSConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td>
<td>New WMS Server<br/><i>esri_mapping_WMSConnectionButton</i><br/>            Connect to a WMS server. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WMSConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew32.png"></span></td>
<td>New WMS Server<br/><i>esri_mapping_WMSConnectionToFavoritesButton</i><br/>            Connect to a WMS server. Add the connection to project favorites.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WMTSConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td>
<td>New WMTS Server<br/><i>esri_mapping_WMTSConnectionButton</i><br/>            Connect to a WMTS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_WMTSConnectionToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew32.png"></span></td>
<td>New WMTS Server<br/><i>esri_mapping_WMTSConnectionToFavoritesButton</i><br/>            Connect to a WMTS server. Add the connection to project favorites.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_onlineItemDelete"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete<br/><i>esri_onlineItemDelete</i><br/>            Delete an online item.<br/>Condition: <i>esri_core_projectitem_can_delete</i></td>
</tr>
<tr>
<td><span title="esri_packageItemUnpackOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br/><i>esri_packageItemUnpackOpenButton</i><br/>            Unpack a map package. Add a copy of the map it contains to the project. Future changes to or downloads of the map package are not reflected in the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Privileges...<br/><i>esri_PrivilegesButton</i><br/>            Manage access privileges on this item.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectAddParcelType"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAddGreen32.png"></span></td>
<td>Add Parcel Type<br/><i>esri_projectAddParcelType</i><br/>            Add parcel type to Parcel Fabric.<br/>Condition: <i>esri_mapping_openProjectState</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddAGSUserConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td>
<td>New ArcGIS Server Connection<br/><i>esri_projectItemAddAGSUserConnection</i><br/>            Connect to ArcGIS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddAGSUserConnectionToFavorites"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerArcGISNew16.png"></span></td>
<td>New ArcGIS Server Connection<br/><i>esri_projectItemAddAGSUserConnectionToFavorites</i><br/>            Connect to ArcGIS Server as a user. Add the connection to the project.A new server connection file is created in your roaming profile and is referenced by project favorites.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add To Project<br/><i>esri_projectItemAddToProjectButton</i><br/>            Add an existing file geodatabase or database connection file to the project. The project saves a reference to the file geodatabase or database connection file.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddWCSConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWCSNew16.png"></span></td>
<td>New WCS Server Connection<br/><i>esri_projectItemAddWCSConnection</i><br/>            Connect to a WCS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddWFSConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWFSNew16.png"></span></td>
<td>New WFS Server Connection<br/><i>esri_projectItemAddWFSConnection</i><br/>            Connect to a WFS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddWMSConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMSNew16.png"></span></td>
<td>New WMS Server Connection<br/><i>esri_projectItemAddWMSConnection</i><br/>            Connect to a WMS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddWMTSConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerWMTSNew16.png"></span></td>
<td>New WMTS Server Connection<br/><i>esri_projectItemAddWMTSConnection</i><br/>            Connect to a WMTS Server as a user. Add the connection to the project.A new server connection file is created in the project's home folder and is referenced by the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemEditMetadata"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil32.png"></span></td>
<td>Edit Metadata<br/><i>esri_projectItemEditMetadata</i><br/>            Edit the item's metadata<i></i></td>
</tr>
<tr>
<td><span title="esri_projectItemPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_projectItemPropertiesButton</i><br/>            Show project item properties.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemServerConnectionRefreshItemAsync"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh16.png"></span></td>
<td>Refresh<br/><i>esri_projectItemServerConnectionRefreshItemAsync</i><br/>Update the contents list to include any items that were recently added to this location.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemServerConnectionRemove"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_projectItemServerConnectionRemove</i><br/>Remove the server connection from the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemViewMetadata"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td>
<td>View Metadata<br/><i>esri_projectItemViewMetadata</i><br/>            View the item's metadata<i></i></td>
</tr>
<tr>
<td></td> 
<td>Register As Versioned...<br/><i>esri_RegisterAsVersionedButton</i><br/>            Register data as versioned to allow concurent editing. Only the data owner can register it as versioned.<br/>Condition: <i>esri_projectItem_SelectedItemIsNotVersioned</i></td>
</tr>
<tr>
<td></td> 
<td>Register with Geodatabase<br/><i>esri_RegisterWithGdbButton</i><br/>            Register the data with the Geodatabase.<br/>Condition: <i>esri_projectItem_isNotRegisteredWithGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_removeFavoriteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove16.png"></span></td>
<td>Remove<br/><i>esri_removeFavoriteButton</i><br/>            Remove the item from project favorites. The reference to the item is removed, but the item is not deleted. The item remains in all projects to which it was previously added.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_SqlitePropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_SqlitePropertiesButton</i><br/>            Displays properties of database.<br/>Condition: <i>esri_projectItem_DefaultGDBSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_SubtypesViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView16.png"></span></td>
<td>Subtypes<br/><i>esri_SubtypesViewButton</i><br/>            Edit subtypes.<br/>Condition: <i>esri_projectItem_openSubtypesCondition</i></td>
</tr>
<tr>
<td><span title="esri_taskItemTaskImportOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br/><i>esri_taskItemTaskImportOpenButton</i><br/>            The task file will be added to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Uncompress<br/><i>esri_UncompressFileGdbButton</i><br/>            Uncompress this data.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Uncompress<br/><i>esri_UncompressFileGdbItemButton</i><br/>            Uncompress this data.<br/>Condition: <i>esri_projectItem_SelectedItemIsCompressedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Unregister As Versioned<br/><i>esri_UnregisterAsVersionedButton</i><br/>            Unregister data as versioned.<br/>Condition: <i>esri_projectItem_SelectedItemIsVersionedCondition</i></td>
</tr>
<tr>
<td><span title="esri_VersionsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager16.png"></span></td>
<td>Versions<br/><i>esri_VersionsViewButton</i><br/>            Edit versions.<br/>Condition: <i>esri_projectItem_openVersionsCondition</i></td>
</tr>
<tr>
<td><span title="esri_webMapItemAddToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add And Open<br/><i>esri_webMapItemAddToProjectButton</i><br/>            Converts the web map to an ArcGIS Pro map and adds it to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_WorkspaceDomainsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView16.png"></span></td>
<td>Domains<br/><i>esri_WorkspaceDomainsViewButton</i><br/>            Edit domains.<br/>Condition: <i>esri_projectItem_openDomainsCondition</i></td>
</tr>
</table>
<h4><a id="core">Core</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_core_editCopyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy<br/><i>esri_core_editCopyButton</i><br/>Copy selection to the clipboard.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Copy Path<br/><i>esri_core_editCopyPaths</i><br/>            Copy the path of the selected items to the Clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_editCutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td>
<td>Cut<br/><i>esri_core_editCutButton</i><br/>Cut selection to the clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_editDeleteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete<br/><i>esri_core_editDeleteButton</i><br/>Delete the selection.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_editPasteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_core_editPasteButton</i><br/>Paste from clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_editPasteSpecialButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste Special<br/><i>esri_core_editPasteSpecialButton</i><br/>            Paste special from clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_exitApplicationButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close16.png"></span></td>
<td>Exit<br/><i>esri_core_exitApplicationButton</i><br/>Close the ArcGIS Pro application.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_newProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectNew16.png"></span></td>
<td>New<br/><i>esri_core_newProjectButton</i><br/>Create a new project.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_openProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectOpenState32.png"></span></td>
<td>Open<br/><i>esri_core_openProjectButton</i><br/>Open an existing project.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewCaptureThumbnail"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create Thumbnail<br/><i>esri_core_previewCaptureThumbnail</i><br/>            Captures thumbnail from the preview area and updates metadata.<br/>Condition: <i>esri_core_previewCaptureThumbnail_condition</i></td>
</tr>
<tr>
<td><span title="esri_core_previewFixedZoomInButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Fixed Zoom In<br/><i>esri_core_previewFixedZoomInButton</i><br/>            Zoom in a fixed distance.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewFixedZoomOutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Fixed Zoom Out<br/><i>esri_core_previewFixedZoomOutButton</i><br/>            Zoom out a fixed distance.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewNextExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next Extent<br/><i>esri_core_previewNextExtentButton</i><br/>            Go to the next extent.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewPrevExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous Extent<br/><i>esri_core_previewPrevExtentButton</i><br/>            Go to the previous extent.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewZoomFullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td>
<td>Zoom Full Extent<br/><i>esri_core_previewZoomFullButton</i><br/>            Zoom to the full extent of the data in the view.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_previewZoomToSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td>
<td>Zoom To Selection<br/><i>esri_core_previewZoomToSelectionButton</i><br/>            Zoom to the selected features of all layers.<br/>Condition: <i>esri_core_previewZoomToSelectionButton</i></td>
</tr>
<tr>
<td></td> 
<td>Columns<br/><i>esri_core_projectDetailsView</i><br/>            Display information for each item in columns.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td><span title="esri_core_projectTilesView"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td>
<td>Tiles<br/><i>esri_core_projectTilesView</i><br/>            Display a thumbnail and other information on tiles.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td><span title="esri_core_projectViewClearSort"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td>
<td>Default Sort<br/><i>esri_core_projectViewClearSort</i><br/>            Remove sorting that was applied to the contents list. Returns items in the list to their original order.<br/>Condition: <i>esri_core_resourcesPane</i></td>
</tr>
<tr>
<td><span title="esri_core_redoButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td>
<td>Redo<br/><i>esri_core_redoButton</i><br/>Redo the previous operation.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_rename"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericPencil16.png"></span></td>
<td>Rename<br/><i>esri_core_rename</i><br/>            Rename the project item.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_saveProjectAsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSaveAs32.png"></span></td>
<td>Save As<br/><i>esri_core_saveProjectAsButton</i><br/>Save a copy of the ArcGIS Project file to a new location or with a new name.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_core_saveProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectSave32.png"></span></td>
<td>Save<br/><i>esri_core_saveProjectButton</i><br/>Save the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_core_showContentsDockPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowShow32.png"></span></td>
<td>Contents<br/><i>esri_core_showContentsDockPane</i><br/>            Show the Contents pane.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Help<br/><i>esri_core_showHelpButton</i><br/>Get Help for the application.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_showOptionsSheetButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Options<br/><i>esri_core_showOptionsSheetButton</i><br/>Show the Options dialog box.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_showProjectDockPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td>
<td>Catalog Pane<br/><i>esri_core_showProjectDockPane</i><br/>            Show the Catalog pane. You can access items in and available to the project, whether they are available on a local or network computer, or from a database, a server, ArcGIS Online, or your organization's portal.With the Catalog pane you can drag and drop items onto a map, a model, or a tool parameter. Access geoprocessing and raster function history, and add your favorite items to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_core_showProjectView"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProject32.png"></span></td>
<td>Catalog View<br/><i>esri_core_showProjectView</i><br/>            Open a view that provides access to items in and available to the project. All items and actions that are available in the Catalog pane are also available in the Catalog view. You can also access detailed information about available items.With the Catalog view you can sort items, preview spatial data, edit an item’s metadata, manage styles and other items, and add your favorite items to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_core_syncPortalItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td>
<td>Update<br/><i>esri_core_syncPortalItemButton</i><br/>            Update this map or scene with changes made to the source web map or web scene on the active portal. The copy of the portal item in the project is deleted, and the current version of the original portal item is added to the project. For example, update the copy of the web map in your project so you have the latest changes to its symbology.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_undoButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Undo<br/><i>esri_core_undoButton</i><br/>Undo the previous operation.<i></i></td>
</tr>
<tr>
<td><span title="esri_core_unlinkPortalItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOverlayLinked16.png"></span></td>
<td>Unlink<br/><i>esri_core_unlinkPortalItemButton</i><br/>            Unlink portal item<i></i></td>
</tr>
</table>
<h4><a id="datareviewer">DataReviewer</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_dataReviewer_ActivateUpdateResultsPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerUpdateResults16.png"></span></td>
<td>Update Results<br/><i>esri_dataReviewer_ActivateUpdateResultsPane</i><br/>            Open update results pane to update result status.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_addBatchJobsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerBatchChecksAdd32.png"></span></td>
<td>Add Reviewer Batch Jobs<br/><i>esri_dataReviewer_addBatchJobsButton</i><br/>Add existing Batch Jobs to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_addReviewerConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResourcesAdd32.png"></span></td>
<td>Add Reviewer Results<br/><i>esri_dataReviewer_addReviewerConnectionButton</i><br/>            Add Data Reviewer quality control results to your project. Results represent a feature or row that has been marked as an anomaly by data validation or manual inspection.  It contains information about the source of the anomaly and may include a geometry.            Results are organized by session and stored in feature classes and tables in either a file or enterprise geodatabase.  The project saves a reference to the workspace and associated sessions.<br/>Condition: <i>esri_datareviewer_reviewerWorkspaceCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJob_currentMapExtent"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksActivMap16.png"></span></td>
<td>Active Map Extent<br/><i>esri_dataReviewer_batchJob_currentMapExtent</i><br/>            Run batch job on all data sources in the active map extent using the Execute Reviewer Batch Job geoprocessing tool.<br/>Condition: <i>esri_dataReviewer_executeBatchJobCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJob_fullDatabase"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerExecuteBatchChecksFullDatabase32.png"></span></td>
<td>Full Database<br/><i>esri_dataReviewer_batchJob_fullDatabase</i><br/>            Run batch job on all data sources in the active map using the Execute Reviewer Batch Job geoprocessing tool.<br/>Condition: <i>esri_dataReviewer_executeBatchJobCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_BatchJob_Remove"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_dataReviewer_BatchJob_Remove</i><br/>            Remove the reference to the selected Data Reviewer Batch Job from the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_batchJobAddToProjectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Project<br/><i>esri_dataReviewer_batchJobAddToProjectButton</i><br/>            Add an existing reviewer batch job to the project. The project saves a reference to the reviewer batch job file.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_CloseManageQuality"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Close32.png"></span></td>
<td>Close Manage Quality<br/><i>esri_dataReviewer_CloseManageQuality</i><br/>            Close the Manage Quality ribbon.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_DeleteReviewerRules"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_dataReviewer_DeleteReviewerRules</i><br/>            Delete selected rules.<br/>Condition: <i>esri_dataReviewer_deleteRuleCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_evalFeaturesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EvaluateFeatures32.png"></span></td>
<td>Browse Features<br/><i>esri_dataReviewer_evalFeaturesButton</i><br/>            Browse features selected in your map and create error results for features that fail visual review.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_EvalFeaturesFlash"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br/><i>esri_dataReviewer_EvalFeaturesFlash</i><br/>            Flash selected feature<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_EvalFeaturesPanTo"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanToSelectedItems16.png"></span></td>
<td>Pan To<br/><i>esri_dataReviewer_EvalFeaturesPanTo</i><br/>            Pan to selected features<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_EvalFeaturesZoomTo"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToSelectedItems16.png"></span></td>
<td>Zoom To<br/><i>esri_dataReviewer_EvalFeaturesZoomTo</i><br/>            Zoom to selected features<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ImportRules"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerImportRules32.png"></span></td>
<td>Import...<br/><i>esri_dataReviewer_ImportRules</i><br/>            TDB.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ManageQuality"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerLifecycleVerified32.png"></span></td>
<td>Manage Quality<br/><i>esri_dataReviewer_ManageQuality</i><br/>            Improve data quality using automated tools to detect, track and report errors.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_OpenMetadataSelectedItems"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MetadataDocument32.png"></span></td>
<td>Open<br/><i>esri_dataReviewer_OpenMetadataSelectedItems</i><br/>            Open the metadata of the selected item.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_OpenRulesViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerReviewerRule32.png"></span></td>
<td>Reviewer Rules<br/><i>esri_dataReviewer_OpenRulesViewButton</i><br/>            Show the Reviewer Rules view.            A Reviewer Rule enables you to detect data which does not comply with quality requirements defined by your organization. Non-compliant data are returned as Reviewer Results to assist in corrective workflows that improve quality.<br/>Condition: <i>esri_dataReviewer_RelevantLayersCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_PanToSelectedItems"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanToSelectedItems16.png"></span></td>
<td>Pan To Results<br/><i>esri_dataReviewer_PanToSelectedItems</i><br/>            Pan to result geometry. If result geometry is empty it will pan to the feature geometry.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_AddSession"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add Session...<br/><i>esri_dataReviewer_ReviewResults_AddSession</i><br/>            Add an existing Reviewer session to the project. This allows you to view the results in the Reviewer Results pane. You can add more than one session to the connection, but can only view the results for one session at a time.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_NewSession"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerSessionNew32.png"></span></td>
<td>New Session...<br/><i>esri_dataReviewer_ReviewResults_NewSession</i><br/>            Create a new Reviewer session to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_RemoveConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove Results Connection<br/><i>esri_dataReviewer_ReviewResults_RemoveConnection</i><br/>            Remove a connection to results stored in an existing Reviewer workspace.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ReviewResults_UpdateConnection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerConnection16.png"></span></td>
<td>Update Results Connection...<br/><i>esri_dataReviewer_ReviewResults_UpdateConnection</i><br/>            Update a connection to results referenced by the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_DeleteSession"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete...<br/><i>esri_dataReviewer_Session_DeleteSession</i><br/>            Delete the item from the project. The project's reference to the selected session is removed from the project and permanantly deleted from the Data Reviewer workspace.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_MakeDefault"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br/><i>esri_dataReviewer_Session_MakeDefault</i><br/>            Make this Session the default Session for the project that is currently open.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_OpenResults"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataReviewerResultsShow16.png"></span></td>
<td>Open<br/><i>esri_dataReviewer_Session_OpenResults</i><br/>            View the session results in the Reviewer Results pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_Session_RemoveSession"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_dataReviewer_Session_RemoveSession</i><br/>            Remove the reference to the session from the project.<br/>Condition: <i>esri_dataReviewer_RemoveSessionCondition</i></td>
</tr>
<tr>
<td><span title="esri_dataReviewer_ZoomToSelectedItems"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomToSelectedItems16.png"></span></td>
<td>Zoom To Results<br/><i>esri_dataReviewer_ZoomToSelectedItems</i><br/>            Zoom to result geometry. If result geometry is empty it will zoom to the feature geometry.<i></i></td>
</tr>
</table>
<h4><a id="editing">Editing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_editing_AbsoluteXYZContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td>
<td>Absolute X,Y,Z...<br/><i>esri_editing_AbsoluteXYZContextMenuItem</i><br/>Add a vertex point at the specified x,y,z location.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add to Favorites<br/><i>esri_editing_addFavoriteCommand</i><br/>Add to favorite commands.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add to Tools Gallery<br/><i>esri_editing_addGalleryCommand</i><br/>Add to the gallery of commands.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_addToFeatureClass"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPointTool32.png"></span></td>
<td>Add To Feature Class<br/><i>esri_editing_addToFeatureClass</i><br/>            Add To Feature Class. This tool consumes credits when used with the world locator.<br/>Condition: <i>esri_editing_PointTemplate_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_AlignEdgeCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignEdge32.png"></span></td>
<td>Align Edge<br/><i>esri_editing_AlignEdgeCommand</i><br/>Align a topological edge to its nearest face by clicking.<br/>Condition: <i>esri_editing_TopologyCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_AlignFeaturesCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAlignToShape32.png"></span></td>
<td>Align Features<br/><i>esri_editing_AlignFeaturesCommand</i><br/>            Align Features closes gaps between adjacent polyline or polygon features using a traced line and a buffer tolerance.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_AngleCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>Angle...<br/><i>esri_editing_AngleCommand</i><br/>Rotate by an angle.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add Leader<br/><i>esri_editing_annotationAddLeaderButton</i><br/>Add a leader or callout to the selected annotation feature. If the annotation has a leader defined in its symbol, it will be applied. Otherwise, the leader defined in the Editing Options dialog box is used.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Convert to Multiple Parts<br/><i>esri_editing_annotationConvertToMultiPartButton</i><br/>Convert an annotation feature containing multiple words into a series of single-word elements so you can edit the position of individual words. Spaces are used to determine each part.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Convert to Single Part<br/><i>esri_editing_annotationConvertToSinglePartButton</i><br/>Convert a multipart annotation feature to a single part. The first part determines the location and type of the single-part annotation.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Delete Leader<br/><i>esri_editing_annotationDeleteLeaderButton</i><br/>Remove the leader or callout line from the selected annotation feature.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Flip Annotation<br/><i>esri_editing_annotationFlipAnnotationButton</i><br/>Flip the selected annotation feature by 180 degrees.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Curved<br/><i>esri_editing_annotationMakeCurvedButton</i><br/>Make the annotation curved.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_annotationMakeHorizontalButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoHorizontalTool32.png"></span></td>
<td>Horizontal<br/><i>esri_editing_annotationMakeHorizontalButton</i><br/>Make the annotation horizontal.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Straight<br/><i>esri_editing_annotationMakeStraightButton</i><br/>Make the annotation straight.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Stack<br/><i>esri_editing_annotationStackButton</i><br/>Stack the selected annotation feature into two or more lines of text. A space is used as the delimiter for stacking individual words.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Unstack<br/><i>esri_editing_annotationUnstackButton</i><br/>Make the selected annotation feature into a single line of text. A space is used as the delimiter for unstacking individual words.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ArcConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingArcConstructor32.png"></span></td>
<td>Arc Segment<br/><i>esri_editing_ArcConstructor</i><br/>            Create a circular arc by setting the start point the location where the curve passes, and the end point.  Press R to enter a radius.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddNewToRelationshipContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseRelationshipSelect32.png"></span></td>
<td>Add New To Relationship<br/><i>esri_editing_Attributes_AddNewToRelationshipContextMenuItem</i><br/>            Add a new nonspatial object to the relationship for the selected feature.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectRelatedRecords32.png"></span></td>
<td>Add Selected To Relationship<br/><i>esri_editing_Attributes_AddSelectedToRelationshipContextMenuItem</i><br/>            Add this feature to the relationship with the related feature or record. Requires a relationship class.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_AddToMapContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Map<br/><i>esri_editing_Attributes_AddToMapContextMenuItem</i><br/>            Add the related feature layer or table to the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_ClearSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear Selection<br/><i>esri_editing_Attributes_ClearSelectionContextMenuItem</i><br/>            Deselect all currently selected features.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_CopyAttributesContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy Attributes<br/><i>esri_editing_Attributes_CopyAttributesContextMenuItem</i><br/>            Copy Attributes to clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_DeleteSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_editing_Attributes_DeleteSelectionContextMenuItem</i><br/>            Delete 'selected' items.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_FlashSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br/><i>esri_editing_Attributes_FlashSelectionContextMenuItem</i><br/>Flash the selected feature.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_LayerPropertiesContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Layer Properties<br/><i>esri_editing_Attributes_LayerPropertiesContextMenuItem</i><br/>            Show the properties for the selected layers.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplateFromFeature32.png"></span></td>
<td>New Template From Feature<br/><i>esri_editing_Attributes_NewTemplateFromFeatureContextMenuItem</i><br/>            Create a new feature template based on the feature you select in your map.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_OnlySelectThisContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect32.png"></span></td>
<td>Only Select This<br/><i>esri_editing_Attributes_OnlySelectThisContextMenuItem</i><br/>            Remove all other features from the selection.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_OpenTableContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Attribute Table<br/><i>esri_editing_Attributes_OpenTableContextMenuItem</i><br/>            Open the attribute table for this layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_OpenTableWithSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Attribute Table Showing Selection<br/><i>esri_editing_Attributes_OpenTableWithSelectionContextMenuItem</i><br/>            Open the attribute table for this layer to show the selected features.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_PanToSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected16.png"></span></td>
<td>Pan To<br/><i>esri_editing_Attributes_PanToSelectionContextMenuItem</i><br/>            Pan to the selected feature(s).<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_PasteAttributesContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste Attributes<br/><i>esri_editing_Attributes_PasteAttributesContextMenuItem</i><br/>            Paste Attributes from clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td>
<td>Remove All From Relationship<br/><i>esri_editing_Attributes_RemoveAllFromRelationshipContextMenuItem</i><br/>            Remove all features or records from this relationship.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_RemoveFromRelationshipContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRelationshipRemove32.png"></span></td>
<td>Remove From Relationship<br/><i>esri_editing_Attributes_RemoveFromRelationshipContextMenuItem</i><br/>            Remove this feature or record from the relationship with the related feature or record. This does not delete the feature or record from the table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_SelectContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd32.png"></span></td>
<td>Select<br/><i>esri_editing_Attributes_SelectContextMenuItem</i><br/>            Add this feature to the selection.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Standalone Table Properties<br/><i>esri_editing_Attributes_StandaloneTablePropertiesContextMenuItem</i><br/>            Show the properties for the selected table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_UnselectContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Unselect<br/><i>esri_editing_Attributes_UnselectContextMenuItem</i><br/>            Remove this feature from the selection.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Attributes_ZoomToSelectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_Attributes_ZoomToSelectionContextMenuItem</i><br/>            Zoom to the selected feature(s).<i></i></td>
</tr>
<tr>
<td></td> 
<td>Start Deleting Vertices<br/><i>esri_editing_beginDeleteMode</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_BezierConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBezierCurveConstructor32.png"></span></td>
<td>Bezier Curve Segment<br/><i>esri_editing_BezierConstructor</i><br/>            Create a smooth Bezier curve where the shape is defined by two vertices and a handle that radiates from each vertex.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_BufferFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingBuffer32.png"></span></td>
<td>Buffer<br/><i>esri_editing_BufferFeatures</i><br/>            Buffer traverses each of the input feature's vertices and creates buffer offsets. Output buffer features are created from those offsets.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>To Bezier Curve<br/><i>esri_editing_changesegment_ToBezierCurveCommand</i><br/>            Change this segment to a bezier curve.<i></i></td>
</tr>
<tr>
<td></td> 
<td>To Circular Arc<br/><i>esri_editing_changesegment_ToCircularArcCommand</i><br/>            Change this segment to a circular arc.<i></i></td>
</tr>
<tr>
<td></td> 
<td>To Line<br/><i>esri_editing_changesegment_ToLineCommand</i><br/>            Change this segment to a straight line.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ClearSketch"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchDiscard32.png"></span></td>
<td>Cancel<br/><i>esri_editing_ClearSketch</i><br/>Discard the changes and exit the current operation.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ClipCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures32.png"></span></td>
<td>Clip<br/><i>esri_editing_ClipCommand</i><br/>            Clip all editable and visible features that touch or are within a buffered distance from selected features.<br/>Condition: <i>esri_editing_2DMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ClipCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingClipFeatures32.png"></span></td>
<td>Clip<br/><i>esri_editing_ClipCommand</i><br/>              Clip all editable and visible features that touch or are within a buffered distance from selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ConstructPointsAlongLineCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstructPoints32.png"></span></td>
<td>Create Points Along Line<br/><i>esri_editing_ConstructPointsAlongLineCommand</i><br/>Create point features along a line.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Construct Polygons<br/><i>esri_editing_ConstructPolygons</i><br/>            Create new polygons from the shapes of selected line features.<br/>Condition: <i>esri_editing_2DMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ContinueFeature"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td>
<td>Continue Feature<br/><i>esri_editing_ContinueFeature</i><br/>            Continue sketching the selected feature.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_CreateAllTemplates"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplatesForLayer16.png"></span></td>
<td>Create all templates<br/><i>esri_editing_CreateAllTemplates</i><br/>Create templates automatically for all layers in the highlighted map, group layer, or layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_CycleThroughFindText"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td>
<td>Cycle through<br/><i>esri_editing_CycleThroughFindText</i><br/>            Cycle through all items returned by Find Text tool.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_DeflectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeflectionConstructor32.png"></span></td>
<td>Deflection...<br/><i>esri_editing_DeflectionContextMenuItem</i><br/>Draw the segment at a specified angle from the last segment.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DeleteAllTemplates"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete all templates<br/><i>esri_editing_DeleteAllTemplates</i><br/>Delete all the templates in the highlighted map, group layer, or layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DeleteVertexContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete Vertex<br/><i>esri_editing_DeleteVertexContextMenuItem</i><br/>Delete the right-clicked vertex.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DelSelFeaturesBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_editing_DelSelFeaturesBtn</i><br/>Delete the selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_DelSelFeaturesShortcut"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete (Shortcut)<br/><i>esri_editing_DelSelFeaturesShortcut</i><br/>            Delete the selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_DeltaXYZContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td>
<td>Delta X,Y,Z...<br/><i>esri_editing_DeltaXYZContextMenuItem</i><br/>Add a vertex point at the specified x,y,z location.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DirectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDirectionConstructor32.png"></span></td>
<td>Direction...<br/><i>esri_editing_DirectionContextMenuItem</i><br/>Draw the segment at a specified angular direction.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DirectionDistanceContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceDirectionConstructor32.png"></span></td>
<td>Direction/Distance...<br/><i>esri_editing_DirectionDistanceContextMenuItem</i><br/>Add a vertex point at the angle and the distance specified.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DiscardEditsBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDiscardEdits32.png"></span></td>
<td>Discard<br/><i>esri_editing_DiscardEditsBtn</i><br/>Discard all unsaved edits.<br/>Condition: <i>esri_editing_HasEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_DistanceContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDistanceConstructor32.png"></span></td>
<td>Distance...<br/><i>esri_editing_DistanceContextMenuItem</i><br/>Draw the segment at a specified distance from the last vertex.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_DuplicateVerticalCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td>
<td>Duplicate Vertical<br/><i>esri_editing_DuplicateVerticalCommand</i><br/>            Duplicate Z-aware features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_DuplicateVerticalContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDuplicateVertical32.png"></span></td>
<td>Duplicate Vertical<br/><i>esri_editing_DuplicateVerticalContextMenuItem</i><br/>            Duplicate Z-aware features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesAdd"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAddVertex32.png"></span></td>
<td>Add<br/><i>esri_editing_EditVerticesAdd</i><br/>Click a segment to add a vertex. To exit this mode, click Finish or another command.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesContinue"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditLine32.png"></span></td>
<td>Continue Feature<br/><i>esri_editing_EditVerticesContinue</i><br/>            Continue sketching vertices.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesDelete"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDeleteVertex32.png"></span></td>
<td>Delete<br/><i>esri_editing_EditVerticesDelete</i><br/>Click a vertex to delete it. To exit this mode, click Finish or another command.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesModifyFeature"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingEditVertices32.png"></span></td>
<td>Vertices<br/><i>esri_editing_EditVerticesModifyFeature</i><br/>            Add, move, or delete vertices and segments for the selected feature.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesMove"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td>
<td>Move<br/><i>esri_editing_EditVerticesMove</i><br/>Move the selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesNormal"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSelectVertexLassoTool32.png"></span></td>
<td>Normal<br/><i>esri_editing_EditVerticesNormal</i><br/>Drag a vertex or segment. To exit this mode, click Finish or another command.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesRotate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td>
<td>Rotate<br/><i>esri_editing_EditVerticesRotate</i><br/>Rotate the selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesScale"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingScaleTool32.png"></span></td>
<td>Scale<br/><i>esri_editing_EditVerticesScale</i><br/>Scale the selected features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EditVerticesText"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAnnoEditTool32.png"></span></td>
<td>Annotation<br/><i>esri_editing_EditVerticesText</i><br/>            Edit Annotation features.<br/>Condition: <i>esri_editing_2DMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_EllipseHeightContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td>
<td>Height...<br/><i>esri_editing_EllipseHeightContextMenuItem</i><br/>            Draw an ellipse with a specified height.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_EllipseWidthContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingWidth32.png"></span></td>
<td>Width...<br/><i>esri_editing_EllipseWidthContextMenuItem</i><br/>            Draw an ellipse with a specified width.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Stop Deleting Vertices<br/><i>esri_editing_endDeleteMode</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_EndPointArcConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMidpointArcSegmentTool32.png"></span></td>
<td>End Point Arc Segment<br/><i>esri_editing_EndPointArcConstructor</i><br/>            Create a circular arc segment by placing the start and end points of the curve and defining a radius.  Press R to enter a radius.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorClearSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td>
<td>Clear<br/><i>esri_editing_errorInspectorClearSelectionButton</i><br/>            Deselect all the currently selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorFlashButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br/><i>esri_editing_errorInspectorFlashButton</i><br/>            Flash the shape of the error feature in the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMapExtentFilter"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent16.png"></span></td>
<td>Map Extent<br/><i>esri_editing_errorInspectorMapExtentFilter</i><br/>            Show errors in the current map extent. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMarkAsErrors"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td>
<td>Clear Exception<br/><i>esri_editing_errorInspectorMarkAsErrors</i><br/>            Mark the selected errors as errors. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorMarkAsExceptions"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td>
<td>Mark As Exception<br/><i>esri_editing_errorInspectorMarkAsExceptions</i><br/>            Mark the selected errors as exceptions. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorPanToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToRow16.png"></span></td>
<td>Pan To<br/><i>esri_editing_errorInspectorPanToButton</i><br/>            Pan the map to the error feature in the current row.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorPopupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool16.png"></span></td>
<td>Pop-up<br/><i>esri_editing_errorInspectorPopupButton</i><br/>            View focused information about the error feature in the current row within a configurable pop-up window.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectAllButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br/><i>esri_editing_errorInspectorSelectAllButton</i><br/>            Select all rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectErrorFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectTopologyFeatures16.png"></span></td>
<td>Features<br/><i>esri_editing_errorInspectorSelectErrorFeatures</i><br/>            Select the features that created the errors in the selected rows. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSelectRowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectUnselect16.png"></span></td>
<td>Select/Unselect<br/><i>esri_editing_errorInspectorSelectRowButton</i><br/>            Toggle selection of the current row.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorSwitchSelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Switch<br/><i>esri_editing_errorInspectorSwitchSelButton</i><br/>            Switch selected rows.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Show Shape Length/Area<br/><i>esri_editing_errorInspectorToggleShapeLengthArea</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorTopologyRuleFilter"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter16.png"></span></td>
<td>Rules<br/><i>esri_editing_errorInspectorTopologyRuleFilter</i><br/>            Enable filtering for topology rules. <i></i></td>
</tr>
<tr>
<td></td> 
<td>Topology Rule...<br/><i>esri_editing_errorInspectorTopologyShowRuleButton</i><br/>            View a description and an example graphic of the topology rule violated by this error.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorValidateExtent"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent16.png"></span></td>
<td>Validate Extent<br/><i>esri_editing_errorInspectorValidateExtent</i><br/>            Identify topology errors and symbolize them on layers in the current map extent. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorZoomToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoRow16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_errorInspectorZoomToButton</i><br/>            Zoom in and center the map on the error feature in the current row.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_errorInspectorZoomToSelectedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_errorInspectorZoomToSelectedButton</i><br/>            Zoom in and center the map on the extent of the errors in the selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ExplodeFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td>
<td>Explode<br/><i>esri_editing_ExplodeFeatures</i><br/>            Separate selected multipart features into individual features. These parts become independent features and are assigned identical attributes.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ExtendTrimFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExtendTrim32.png"></span></td>
<td>Extend or Trim<br/><i>esri_editing_ExtendTrimFeatures</i><br/>            Extend or trim polyline features and terminate them where they touch another feature.<br/>Condition: <i>esri_editing_2DMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Find Text<br/><i>esri_editing_FindTextContextMenuItem</i><br/>            Replace the text string with the label expression from the topmost selected feature layer. Selecting feature-linked annotation calculates the text only from the origin feature class. Press the N key to cycle through the possible text strings.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_FinishSketch"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td>
<td>Finish<br/><i>esri_editing_FinishSketch</i><br/>Apply the changes and complete the current operation.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_FinishSketchPart"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinishPart32.png"></span></td>
<td>Finish Part<br/><i>esri_editing_FinishSketchPart</i><br/>            Start a new sketch part.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_GridCancel"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Cancel<br/><i>esri_editing_GridCancel</i><br/>Cancel origin and rotation changes.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_GridCommit"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Commit<br/><i>esri_editing_GridCommit</i><br/>Commit origin and rotation changes.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_GridSetOriginAndRotationCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Editing_Background_Grid_Set_OriginRotation32.png"></span></td>
<td>Set Origin and Rotation<br/><i>esri_editing_GridSetOriginAndRotationCommand</i><br/>            Set the origin and rotation for the grid.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_GridSetOriginCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td>
<td>Set Origin<br/><i>esri_editing_GridSetOriginCommand</i><br/>            Set the origin for the grid.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_GridSetRotationCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td>
<td>Set Rotation<br/><i>esri_editing_GridSetRotationCommand</i><br/>            Set the rotation for the grid.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Group by function<br/><i>esri_editing_groupByFunction</i><br/>Switch between showing list of command and function groups.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_HeightContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingHeight32.png"></span></td>
<td>Height...<br/><i>esri_editing_HeightContextMenuItem</i><br/>            Draw a rectangle with a specified height.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_InsertVertexContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add Vertex<br/><i>esri_editing_InsertVertexContextMenuItem</i><br/>Add a vertex at the right-clicked location.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_InteractiveExplode"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td>
<td>Explode<br/><i>esri_editing_InteractiveExplode</i><br/>            Separate selected multipart features into individual features. These parts become independent features and are assigned identical attributes.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Large Icons<br/><i>esri_editing_largeView</i><br/>Switch to large icon view.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_LineConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingLineTool32.png"></span></td>
<td>Line<br/><i>esri_editing_LineConstructor</i><br/>            Sketch lines on the map.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td></td> 
<td>List<br/><i>esri_editing_listView</i><br/>Switch to list view.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_MakeOnlyEditableLayerCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OnlyEditableLayer32.png"></span></td>
<td>Make this the only editable layer<br/><i>esri_editing_MakeOnlyEditableLayerCommand</i><br/>Makes the highlighted layer the only editable layer in the map.<br/>Condition: <i>esri_mapping_singleEditingEligibleLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_MergeFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td>
<td>Merge<br/><i>esri_editing_MergeFeatures</i><br/>Merge two or more features into an existing feature or union two or more features into a new feature.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_MergeFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td>
<td>Merge<br/><i>esri_editing_MergeFeatures</i><br/>              Merge two or more features into an existing feature or union two or more features into a new feature.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_MoveContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZDeltaContructor32.png"></span></td>
<td>Move...<br/><i>esri_editing_MoveContextMenuItem</i><br/>Move vertex or vertices to the x,y distance specified.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_MoveToContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingXYZAbsoluteContructor32.png"></span></td>
<td>Move To...<br/><i>esri_editing_MoveToContextMenuItem</i><br/>Move vertex to the x,y,z location specified.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_MoveToFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTo32.png"></span></td>
<td>Move To<br/><i>esri_editing_MoveToFeatures</i><br/>            Moves features to a new coordinate location or by an offset distance.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_MpModelSelectorProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td>
<td>Properties<br/><i>esri_editing_MpModelSelectorProperties</i><br/>Edit the model properties of the template.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Set Editing Options<br/><i>esri_editing_openEditingOptionsButton</i><br/>            Set editing options.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Set Map Elevation Surface Properties<br/><i>esri_editing_openMapSurfacesPropertiesButton</i><br/>            Add and specify elevation surface properties for the currently active map.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_editing_ParallelContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainParallel32.png"></span></td>
<td>Parallel<br/><i>esri_editing_ParallelContextMenuItem</i><br/>Draw the segment parallel to the right-clicked segment.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Build<br/><i>esri_editing_parcelBuildButton</i><br/>            Fix Errors by building parcels.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_PerpendicularContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingConstrainPerpendicular32.png"></span></td>
<td>Perpendicular<br/><i>esri_editing_PerpendicularContextMenuItem</i><br/>Draw the segment perpendicular to the right-clicked segment.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_PlanarizeLineFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingPlanarize32.png"></span></td>
<td>Planarize<br/><i>esri_editing_PlanarizeLineFeatures</i><br/>Split selected line features where they intersect and remove any coincident line segments.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_RadiusContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRadius32.png"></span></td>
<td>Radius...<br/><i>esri_editing_RadiusContextMenuItem</i><br/>            Draw a circle with a specified radius.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchAllAddresses"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>All Addresses<br/><i>esri_editing_rematchAllAddresses</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchDefaultSortOrder"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td>
<td>Default Sort Order<br/><i>esri_editing_rematchDefaultSortOrder</i><br/>            Reset sorting of the results to the default order defined by the locator - by score for an individual locator; and  by the order of the participating locators listed  in a composite locator and then by score.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchMapAllSuggestions"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric_B_32.png"></span></td>
<td>Map All Suggestions<br/><i>esri_editing_rematchMapAllSuggestions</i><br/>            Display all suggested candidates on the map.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryCustom"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Custom Query<br/><i>esri_editing_rematchQueryCustom</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryMatchedTied"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Candidates Tied<br/><i>esri_editing_rematchQueryMatchedTied</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryScoreAbove80"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Score 80 - 100<br/><i>esri_editing_rematchQueryScoreAbove80</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryScoreBelow80"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Matched Addresses with Score below 80<br/><i>esri_editing_rematchQueryScoreBelow80</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryUnmatched"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Unmatched Addresses<br/><i>esri_editing_rematchQueryUnmatched</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_rematchQueryUnmatchedTied"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericQuery32.png"></span></td>
<td>Unmatched Addresses with Candidates Tied<br/><i>esri_editing_rematchQueryUnmatchedTied</i><br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Remove from Favorites<br/><i>esri_editing_removeFavoriteCommand</i><br/>Remove from favorite commands.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Remove from Tools Gallery<br/><i>esri_editing_removeGalleryCommand</i><br/>Remove from the gallery of commands.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ReplaceGeometry"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceGeometry32.png"></span></td>
<td>Replace Geometry<br/><i>esri_editing_ReplaceGeometry</i><br/>            Replace the entire shape of a selected point, line, or polygon while maintaining its attribute values. Snap or trace to align the new shape with other features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ReplaceMultiPatchContextCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReplaceMultiPatch32.png"></span></td>
<td>Replace MultiPatch<br/><i>esri_editing_ReplaceMultiPatchContextCommand</i><br/>            Replace the geometry of one or more multipatch features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ReshapeCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingReshapeFeatureTool32.png"></span></td>
<td>Reshape<br/><i>esri_editing_ReshapeCommand</i><br/>Reshape an existing line or polygon feature by drawing the new shape and  crossing the existing feature in at least two places.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Restart showing the constant elevation plane<br/><i>esri_editing_RestartShowingConstantZPlane</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ReverseDirectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFlipLine32.png"></span></td>
<td>Reverse Direction<br/><i>esri_editing_ReverseDirectionContextMenuItem</i><br/>Change the direction of the sketch. The first point added to the sketch becomes the last point.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_RightAngleCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td>
<td>Right Angle<br/><i>esri_editing_RightAngleCommand</i><br/>            Make an angle into a right angle by clicking.<br/>Condition: <i>esri_editing_2DMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_RightAngleLineConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRightAngleConstructor32.png"></span></td>
<td>Line at right angle<br/><i>esri_editing_RightAngleLineConstructor</i><br/>            Sketch lines with right angle on the map.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_SaveEditsBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br/><i>esri_editing_SaveEditsBtn</i><br/>Save all edits made since the last save.  After saving, you cannot undo previous editing operations.<br/>Condition: <i>esri_editing_HasEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ScaleFactorCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>Scale...<br/><i>esri_editing_ScaleFactorCommand</i><br/>Apply a scale factor.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_SegmentDeflectionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSegmentDeflectionConstructor32.png"></span></td>
<td>Segment Deflection...<br/><i>esri_editing_SegmentDeflectionContextMenuItem</i><br/>Draw the segment at a specified angle from the right-clicked segment.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_SelectAllText"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchFinish32.png"></span></td>
<td>Select all<br/><i>esri_editing_SelectAllText</i><br/>            Select the entire annotation text.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowAttributes"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td>
<td>Attributes<br/><i>esri_editing_ShowAttributes</i><br/>Show the Attributes pane. This allows you to view and edit the attributes of selected features.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowCreateFeaturesBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td>
<td>Create<br/><i>esri_editing_ShowCreateFeaturesBtn</i><br/>Show the Create Features pane.  This allows you to create new features in the current map using templates.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Editing<br/><i>esri_editing_ShowEditablityTOC</i><br/>Show layers in the table of contents by whether they're editable.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowEditFeaturesBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingToolBarShow32.png"></span></td>
<td>Modify<br/><i>esri_editing_ShowEditFeaturesBtn</i><br/>Show the Modify Features pane.  This allows you to access commands and tools for modifying features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td></td> 
<td>More Tools...<br/><i>esri_editing_ShowEditFeaturesFromGallery</i><br/>Access commands and tools for modifying features.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowErrorInspector"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td>
<td>Error Inspector<br/><i>esri_editing_ShowErrorInspector</i><br/>            Show the Error Inspector. This enables you to find, sort and fix errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowManageTemplatesBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingOrganizeTemplates32.png"></span></td>
<td>Templates<br/><i>esri_editing_ShowManageTemplatesBtn</i><br/>Manage and customize the feature templates in the current project.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowParcelErrorInspectorBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td>
<td>Error Inspector<br/><i>esri_editing_ShowParcelErrorInspectorBtn</i><br/>            Show the Error Inspector. This enables you to find, sort and fix parcel fabric errors.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New<br/><i>esri_editing_ShowParcelRecordNew</i><br/>            Show the New Record pane.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Search<br/><i>esri_editing_ShowParcelRecordSearch</i><br/>            Show the Records search pane.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowStatusBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingInfo32.png"></span></td>
<td>Status<br/><i>esri_editing_ShowStatusBtn</i><br/>View permissions, warnings, and version status for the maps, layers, and related data in your project.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_ShowTopologyErrorInspectorBtn"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorInspector32.png"></span></td>
<td>Error Inspector<br/><i>esri_editing_ShowTopologyErrorInspectorBtn</i><br/>            Show the Error Inspector. This enables you to find, sort and fix geodatabase topology errors.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Small Icons<br/><i>esri_editing_smallView</i><br/>Switch to small icon view.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_SplitCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td>
<td>Split<br/><i>esri_editing_SplitCommand</i><br/>            Divide a polyline or polygon feature into two features along a splitting line you create across the feature. Click a polyline segment to divide the feature without using a splitting line.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_SplitFeatureCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitFeaturesTool32.png"></span></td>
<td>Split<br/><i>esri_editing_SplitFeatureCommand</i><br/>              Split existing lines and polygons by drawing a line across them.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_SquareAndFinishCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSketchSquareAndFinish32.png"></span></td>
<td>Square and Finish<br/><i>esri_editing_SquareAndFinishCommand</i><br/>Square and finish the sketch.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Start Grabbing Height From View<br/><i>esri_editing_StartGrabbingCurrentZ</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Start Quick Selection mode<br/><i>esri_editing_StartQuickSelection</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Stop Grabbing Height From View<br/><i>esri_editing_StopGrabbingCurrentZ</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Start Quick Selection mode<br/><i>esri_editing_StopQuickSelection</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Stop showing the constant elevation plane<br/><i>esri_editing_StopShowingConstantZPlane</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_StretchTopology"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingStretchProportional32.png"></span></td>
<td>Stretch Topology<br/><i>esri_editing_StretchTopology</i><br/>            Toggle Stretch Topology.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_table_extentFilterButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FilterMapExtent32.png"></span></td>
<td>Extent<br/><i>esri_editing_table_extentFilterButton</i><br/>            Only show records that fall within the current map extent.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_fieldsShowAliasButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td>
<td>Aliases<br/><i>esri_editing_table_fieldsShowAliasButton</i><br/>            Show field aliases instead of (database) field names for this table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_fieldsShowAllButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsTurnAllOn16.png"></span></td>
<td>Show All<br/><i>esri_editing_table_fieldsShowAllButton</i><br/>            Show all fields for this table.<br/>Condition: <i>esri_editing_tablePane</i></td>
</tr>
<tr>
<td><span title="esri_editing_table_fieldsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView16.png"></span></td>
<td>Fields<br/><i>esri_editing_table_fieldsViewButton</i><br/>            Show the fields view for the current table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Load All<br/><i>esri_editing_table_loadAllButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_openSelectedTablePaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Table From Selection<br/><i>esri_editing_table_openSelectedTablePaneButton</i><br/>            Open the attribute table for this layer to show the selected features.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_openSelectedTablePaneMenuButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpenSelected32.png"></span></td>
<td>Attribute Table Showing Selection<br/><i>esri_editing_table_openSelectedTablePaneMenuButton</i><br/>            Open the attribute table for this layer to show the selected features.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_openStandaloneTablePaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Open<br/><i>esri_editing_table_openStandaloneTablePaneButton</i><br/>Open a viewer for the selected table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_openTablePaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableOpen32.png"></span></td>
<td>Attribute Table<br/><i>esri_editing_table_openTablePaneButton</i><br/>            Open the attribute table for this layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_rangeFilterButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRange16.png"></span></td>
<td>Range<br/><i>esri_editing_table_rangeFilterButton</i><br/>            Only show records that fall within the current map range.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Refresh<br/><i>esri_editing_table_refreshTableButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_tableAddFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td>
<td>Add<br/><i>esri_editing_table_tableAddFieldButton</i><br/>            Add a new field in this table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Clear Sort<br/><i>esri_editing_table_tableClearSortButton</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Copy Selected Rows<br/><i>esri_editing_table_tableCopySelectedRowsButton</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Custom Sort<br/><i>esri_editing_table_tableCustomSortButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_table_timeFilterButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapTime16.png"></span></td>
<td>Time<br/><i>esri_editing_table_timeFilterButton</i><br/>            Only show records that fall within the current map time.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableAddJoinButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsAdd16.png"></span></td>
<td>Add Join<br/><i>esri_editing_tableAddJoinButton</i><br/>            Join data to this layer or standalone table based on a common attribute.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableAddRelateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesAdd16.png"></span></td>
<td>Add Relate<br/><i>esri_editing_tableAddRelateButton</i><br/>            Relate data to this layer or standalone table based on a common attribute. Unlike a join, a relate does not append data to the layer or standalone table.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableCalculateFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td>
<td>Calculate Field<br/><i>esri_editing_tableCalculateFieldButton</i><br/>            Set the values of this field by specifying a calculation expression. If any of the rows in the table are currently selected, only the values of the selected rows will be calculated.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableClearSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableClearSelection16.png"></span></td>
<td>Clear<br/><i>esri_editing_tableClearSelectionButton</i><br/>            Deselect all the currently selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableDeleteFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td>
<td>Delete<br/><i>esri_editing_tableDeleteFieldButton</i><br/>            Delete selected field(s) from this table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableDeleteRow"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete Row<br/><i>esri_editing_tableDeleteRow</i><br/>            Delete current row from the table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableDeleteSelected"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteSelection32.png"></span></td>
<td>Delete<br/><i>esri_editing_tableDeleteSelected</i><br/>            Delete selected rows from the table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableExportFeaturesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td>
<td>Export Features<br/><i>esri_editing_tableExportFeaturesButton</i><br/>            Convert a shapefile or geodatabase feature class to a shapefile or geodatabase feature class.<br/>Condition: <i>esri_editing_tables_spatialCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableExportTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td>
<td>Export Table<br/><i>esri_editing_tableExportTableButton</i><br/>Export current table to new table.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableFlashButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br/><i>esri_editing_tableFlashButton</i><br/>            Flash the shape of the feature in the map.<br/>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableHideFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableHideField32.png"></span></td>
<td>Hide Field(s)<br/><i>esri_editing_tableHideFieldButton</i><br/>            Turn selected field(s) off to not show here or in any other dialog.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableHighlightRowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableHighlightUnhighlight16.png"></span></td>
<td>Highlight/Unhighlight<br/><i>esri_editing_tableHighlightRowButton</i><br/>            Toggle highlight of the current row.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableOpenAttachmentsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td>
<td>Manage Attachments<br/><i>esri_editing_tableOpenAttachmentsButton</i><br/>           Open Attachments Manager.<br/>Condition: <i>esri_editing_tablePane_AttachmentsCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tablePanToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToRow16.png"></span></td>
<td>Pan To<br/><i>esri_editing_tablePanToButton</i><br/>            Pan the map to the feature in the current row.<br/>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tablePanToSelectedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToSelection16.png"></span></td>
<td>Pan To<br/><i>esri_editing_tablePanToSelectedButton</i><br/>            Center the map around the features in the selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tablePopupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td>
<td>Pop-up<br/><i>esri_editing_tablePopupButton</i><br/>            View focused information about the contents of layers within a configurable pop-up window.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableRemoveAllJoinsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove All Joins<br/><i>esri_editing_tableRemoveAllJoinsButton</i><br/>            Remove all joined data from the current table.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableRemoveAllRelatesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove All Relates<br/><i>esri_editing_tableRemoveAllRelatesButton</i><br/>            Remove all relates from the current table.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableRemoveJoinButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove Join<br/><i>esri_editing_tableRemoveJoinButton</i><br/>            Remove joined data from the current table.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableRemoveRelateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove Relate<br/><i>esri_editing_tableRemoveRelateButton</i><br/>            Remove the relate from the current table.<br/>Condition: <i>esri_mapping_subtypeGroupLayerParentAndChildNotSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Reselect Highlighted<br/><i>esri_editing_tableReselectHighlightedButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSelectAllButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br/><i>esri_editing_tableSelectAllButton</i><br/>            Select all rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableselectByAttributeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br/><i>esri_editing_tableselectByAttributeButton</i><br/>            Select features by their attribute values.<br/>Condition: <i>esri_editing_tableOpenCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSelectRowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectUnselect16.png"></span></td>
<td>Select/Unselect<br/><i>esri_editing_tableSelectRowButton</i><br/>            Toggle selection of the current row.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSortAscButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ16.png"></span></td>
<td>Sort Ascending<br/><i>esri_editing_tableSortAscButton</i><br/>            Sort the values in this field from lowest to highest (A-Z or 1-9).<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSortCustomButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom16.png"></span></td>
<td>Custom Sort...<br/><i>esri_editing_tableSortCustomButton</i><br/>            Sort the table by multiple fields or make the sort case sensitive.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSortDescButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortDescendingZA16.png"></span></td>
<td>Sort Descending<br/><i>esri_editing_tableSortDescButton</i><br/>            Sort the values in this field from highest to lowest (Z-A or 9-1).<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableStatisticsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Statistics32.png"></span></td>
<td>Statistics<br/><i>esri_editing_tableStatisticsButton</i><br/>            Generate a report of statistics for the selected values in this numeric field. If any of the rows in the table are currently selected, statistics will only be generated for the selected rows.<br/>Condition: <i>esri_editing_tablePane</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSummarizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummaryStatistics32.png"></span></td>
<td>Summarize<br/><i>esri_editing_tableSummarizeButton</i><br/>            Create a summary table grouped by the values in the current field. If any of the rows in the table are currently selected, only the values of the selected rows will be calculated.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableSwitchSelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSwitchSelection16.png"></span></td>
<td>Switch<br/><i>esri_editing_tableSwitchSelButton</i><br/>            Switch selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_tableZoomToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoRow16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_tableZoomToButton</i><br/>            Zoom in and center the map on the feature in the current row.<br/>Condition: <i>esri_editing_tables_spatialCurrentRowCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_tableZoomToSelectedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoSelection16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_tableZoomToSelectedButton</i><br/>            Zoom in and center the map on the extent of the features in the selected rows.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_TangentArcConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTangentArcConstructor32.png"></span></td>
<td>Tangent Curve Segment<br/><i>esri_editing_TangentArcConstructor</i><br/>            Create a circular arc tangent to the previous segment.<br/>Condition: <i>esri_editing_LineSketch_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_templateDelete"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_editing_templateDelete</i><br/>Delete the selected template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateDuplicate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties_B_32.png"></span></td>
<td>Duplicate<br/><i>esri_editing_templateDuplicate</i><br/>Copy the selected template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateNew"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNew32.png"></span></td>
<td>New Group Template<br/><i>esri_editing_templateNew</i><br/>Create a new group template using the selected template as primary template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateNewForLayer"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplatesForLayer32.png"></span></td>
<td>New Group Template<br/><i>esri_editing_templateNewForLayer</i><br/>Create a new group template using the selected template as primary template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateNewFromFeature"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingNewTemplateFromFeature32.png"></span></td>
<td>New Group Template<br/><i>esri_editing_templateNewFromFeature</i><br/>Create a new group template using the selected template as primary template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateNewGroup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTemplateNewGroup32.png"></span></td>
<td>New Group Template<br/><i>esri_editing_templateNewGroup</i><br/>Create a new group template using the selected template as primary template.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New Group Template<br/><i>esri_editing_templateNewPreset</i><br/>Create a new group template using the selected template as primary template.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br/><i>esri_editing_templateProperties</i><br/>Change the template settings, including tools, description, tags, and more.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateRevertOverrides"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Revert changes<br/><i>esri_editing_templateRevertOverrides</i><br/>Restore this value to the value defined by the source data.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_templateSaveAs"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSaveAs32.png"></span></td>
<td>Save As<br/><i>esri_editing_templateSaveAs</i><br/>Create a new template using this template's properties.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Switch Gallery Size<br/><i>esri_editing_ToggleEditFeaturesGallerySize</i><br/>Switch between small and large icons.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_CreateContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingCreateFeaturesWindowShow32.png"></span></td>
<td>Create Feature<br/><i>esri_editing_topology_fix_CreateContextMenuItem</i><br/>            Create a new feature from the error shape. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_DeleteContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete Feature<br/><i>esri_editing_topology_fix_DeleteContextMenuItem</i><br/>            Delete the feature causing the topology error. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_ExplodeContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingExplode32.png"></span></td>
<td>Explode<br/><i>esri_editing_topology_fix_ExplodeContextMenuItem</i><br/>            Create a separate feature for each part of the multipart feature. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_ExtendContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyExtend32.png"></span></td>
<td>Extend<br/><i>esri_editing_topology_fix_ExtendContextMenuItem</i><br/>            Extend the line to snap to the nearest line feature within the specified distance. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MarkAsErrorContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClearException32.png"></span></td>
<td>Clear Exception<br/><i>esri_editing_topology_fix_MarkAsErrorContextMenuItem</i><br/>            Clear the exception.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MarkAsExceptionContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ErrorException32.png"></span></td>
<td>Mark as Exception<br/><i>esri_editing_topology_fix_MarkAsExceptionContextMenuItem</i><br/>           Mark an error as an exception.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MergeContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingFeatureMerge32.png"></span></td>
<td>Merge<br/><i>esri_editing_topology_fix_MergeContextMenuItem</i><br/>            Merge the overlap into one feature and remove it from the others. Choose which feature receives the overlapping portion on the dialog box that appears. This fix can be applied to one error only.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_MergeToLargestContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologymergetolargest32.png"></span></td>
<td>Merge to Largest<br/><i>esri_editing_topology_fix_MergeToLargestContextMenuItem</i><br/>            Merge the shortest line into the longest line, retaining the attributes of the longest line feature. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td></td> 
<td>No Fix Available<br/><i>esri_editing_topology_fix_NoFixContextMenuItem</i><br/>A predefined topology solution is not available. Use other tools to fix the error.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_RemoveOverlapContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td>
<td>Remove Overlap<br/><i>esri_editing_topology_fix_RemoveOverlapContextMenuItem</i><br/>            Remove the overlapping portion of the feature that is causing the error. <i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_RemoveSegmentContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologySubtract32.png"></span></td>
<td>Remove Segment<br/><i>esri_editing_topology_fix_RemoveSegmentContextMenuItem</i><br/>            Remove the segment of the line feature that is causing the error. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SimplifyContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/editingtopologysimplify32.png"></span></td>
<td>Simplify<br/><i>esri_editing_topology_fix_SimplifyContextMenuItem</i><br/>            Remove self-overlapping or self-intersecting line segments from the feature causing the error. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SnapContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingToleranceTool32.png"></span></td>
<td>Snap<br/><i>esri_editing_topology_fix_SnapContextMenuItem</i><br/>            Snap the dangling line feature to the nearest line within the specified tolerance. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_SplitContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSplitLineTool32.png"></span></td>
<td>Split<br/><i>esri_editing_topology_fix_SplitContextMenuItem</i><br/>            Split the features where they intersect. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_topology_fix_TrimContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTopologyTrim32.png"></span></td>
<td>Trim<br/><i>esri_editing_topology_fix_TrimContextMenuItem</i><br/>            Trim the line to the nearest intersecting line feature within the specified distance. This fix can be applied to one or more errors.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Topology Rule...<br/><i>esri_editing_topology_fixTool_ShowRuleButton</i><br/>            View a description and an example graphic of the topology rule violated by this error.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_TraceConstructor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTraceTool32.png"></span></td>
<td>Trace<br/><i>esri_editing_TraceConstructor</i><br/>            Trace existing features on the map. Press O to access options.<br/>Condition: <i>esri_editing_traceConstructor_condition</i></td>
</tr>
<tr>
<td><span title="esri_editing_TracingOptions"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Trace Options...<br/><i>esri_editing_TracingOptions</i><br/>            Set tracing options, including setting an offset and specifying how corners should appear.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Trace Selected Features<br/><i>esri_editing_TracingStartTraceSelected</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Trace Selected Features<br/><i>esri_editing_TracingStopTraceSelected</i><i></i></td>
</tr>
<tr>
<td></td> 
<td>Toggle Tracing Side<br/><i>esri_editing_TracingToggleSide</i><i></i></td>
</tr>
<tr>
<td><span title="esri_editing_Transform"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingAdjustmentAdjust32.png"></span></td>
<td>Transform<br/><i>esri_editing_Transform</i><br/>            Transform features to a new location using displacement vectors.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_TraverseCommand"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Traverse32.png"></span></td>
<td>Traverse<br/><i>esri_editing_TraverseCommand</i><br/>            Create features by entering a traverse.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseDeleteCourseButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_editing_traverseDeleteCourseButton</i><br/>            Delete current course from the traverse.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseFlashButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericFlash16.png"></span></td>
<td>Flash<br/><i>esri_editing_traverseFlashButton</i><br/>            Flash the shape of the course in the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseInsertCourseAfter"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertBelow32.png"></span></td>
<td>Insert After<br/><i>esri_editing_traverseInsertCourseAfter</i><br/>            Insert new course after the currently selected one.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseInsertCourseBefore"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClassBreakInsertAbove32.png"></span></td>
<td>Insert Before<br/><i>esri_editing_traverseInsertCourseBefore</i><br/>            Insert new course before the currently selected one.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_TraverseOptions"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Traverse Options...<br/><i>esri_editing_TraverseOptions</i><br/>            Set options for the traverse tool.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traversePanToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TablePanToRow16.png"></span></td>
<td>Pan To<br/><i>esri_editing_traversePanToButton</i><br/>            Pan the map to the current course.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseSetClosingLocationAfter"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TraverseSetClosingAfter32.png"></span></td>
<td>Set closing location after this course<br/><i>esri_editing_traverseSetClosingLocationAfter</i><br/>            Set closing location after this course.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseSetClosingLocationBefore"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TraverseSetClosingBefore32.png"></span></td>
<td>Set closing location before this course<br/><i>esri_editing_traverseSetClosingLocationBefore</i><br/>            Set closing location before this course.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_traverseZoomToButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableZoomtoRow16.png"></span></td>
<td>Zoom To<br/><i>esri_editing_traverseZoomToButton</i><br/>            Zoom in and center the map on the current course.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_TrimToLengthContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingTrimToLengthConstructor32.png"></span></td>
<td>Trim to Length...<br/><i>esri_editing_TrimToLengthContextMenuItem</i><br/>Trim the line to the specified length. A positive value measures the new length from the first vertex. A negative value subtracts the specified length from the last vertex.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Disconnect<br/><i>esri_editing_UtilityDisconnect</i><br/>Disconnect network features for move.<br/>Condition: <i>esri_editing_EditingMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ValidateParcel"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateAll32.png"></span></td>
<td>Validate All<br/><i>esri_editing_ValidateParcel</i><br/>            Identify parcel errors and symbolize them on layers in the current map.<br/>Condition: <i>esri_editing_TopologyGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ValidateParcelExtent"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent32.png"></span></td>
<td>Validate Extent<br/><i>esri_editing_ValidateParcelExtent</i><br/>            Identify parcel errors and symbolize them on layers in the current map extent.<br/>Condition: <i>esri_editing_TopologyGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ValidateTopology"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateAll32.png"></span></td>
<td>Validate All<br/><i>esri_editing_ValidateTopology</i><br/>Identify topology errors and symbolize them on layers in the current map.<br/>Condition: <i>esri_editing_TopologyGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_ValidateTopologyExtent"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ValidateExtent32.png"></span></td>
<td>Validate Extent<br/><i>esri_editing_ValidateTopologyExtent</i><br/>Identify topology errors and symbolize them on layers in the current map extent.<br/>Condition: <i>esri_editing_TopologyGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_VerticalContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingZDirectionConstuctor32.png"></span></td>
<td>Vertical<br/><i>esri_editing_VerticalContextMenuItem</i><br/>Set the z coordinate.<i></i></td>
</tr>
<tr>
<td><span title="esri_editing_WidthContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingWidth32.png"></span></td>
<td>Width...<br/><i>esri_editing_WidthContextMenuItem</i><br/>            Draw a rectangle with a specified width.<i></i></td>
</tr>
<tr>
<td><span title="esri_editor_ConflictManagerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionConflictsWindow32.png"></span></td>
<td>Conflict Manager<br/><i>esri_editor_ConflictManagerButton</i><br/>            View conflicts.<br/>Condition: <i>esri_editing_reconcileHasConflicts</i></td>
</tr>
<tr>
<td><span title="esri_editor_PostVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionPost-32.png"></span></td>
<td>Post<br/><i>esri_editor_PostVersionButton</i><br/>            Post the versions.<br/>Condition: <i>esri_mapping_TOCSelectionValidForPost_condition</i></td>
</tr>
<tr>
<td><span title="esri_editor_reconcileVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcile32.png"></span></td>
<td>Reconcile<br/><i>esri_editor_reconcileVersionButton</i><br/>            Reconcile the versions.<br/>Condition: <i>esri_mapping_TOCSelectionValidForReconcile_condition</i></td>
</tr>
<tr>
<td><span title="esri_editor_VersionChangesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChanges32.png"></span></td>
<td>Version Changes<br/><i>esri_editor_VersionChangesButton</i><br/>            View changes.<br/>Condition: <i>esri_mapping_TOCSelectionValidForReconcileAndNotFeatureService_condition</i></td>
</tr>
<tr>
<td><span title="esri_editor_versionRefreshMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td>
<td>Refresh<br/><i>esri_editor_versionRefreshMapButton</i><br/>            Refresh the layers in the map for the current selection.<br/>Condition: <i>esri_editing_TOCSelectionValidForRefreshCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_OpenRematchTableContextMenuItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeRematchAddresses32.png"></span></td>
<td>Rematch Addresses...<br/><i>esri_mapping_OpenRematchTableContextMenuItem</i><br/>            Review and rematch the addresses in this feature class.<br/>Condition: <i>esri_mapping_FeatureLayerRematchAddressesCondition</i></td>
</tr>
</table>
<h4><a id="geoprocessing">GeoProcessing</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_datainterop_newETLTool"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FMEgpTool16.png"></span></td>
<td>Spatial ETL Tool<br/><i>esri_datainterop_newETLTool</i><br/>            Add Spatial ETL Tool.<i></i></td>
</tr>
<tr>
<td><span title="esri_datainterop_startWorkbench"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FME_WB32.png"></span></td>
<td>Workbench<br/><i>esri_datainterop_startWorkbench</i><br/>            Workbench is a powerful tool for data conversion, sharing, transformation, validation, and integration.<br/>Condition: <i>esri_geoprocessing_DataInterop_installed</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_ModelTool"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel16.png"></span></td>
<td>Model<br/><i>esri_geoprocessing_Add_ModelTool</i><br/>            Create a new Model in the toolbox.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_ScriptTool"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript16.png"></span></td>
<td>Script<br/><i>esri_geoprocessing_Add_ScriptTool</i><br/>Create a new Script tool in the toolbox.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_Add_Toolset"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolset16.png"></span></td>
<td>Toolset<br/><i>esri_geoprocessing_Add_Toolset</i><br/>Create a new toolset in the toolbox.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add To Favorites<br/><i>esri_geoprocessing_addToFavorities</i><br/>        Add this tool to the Favorites section in the Geoprocessing pane.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add To Analysis Gallery<br/><i>esri_geoprocessing_addToGallery</i><br/>        Add this tool to the Analysis gallery.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add To Model<br/><i>esri_geoprocessing_addToModelBuilder</i><br/>        Add this tool to the Current Model<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_addToolboxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolBoxAdd32.png"></span></td>
<td>Add Toolbox<br/><i>esri_geoprocessing_addToolboxButton</i><br/>Add an existing toolbox to the project. The project saves a reference to the toolbox.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_addToolboxFromFolderButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd32.png"></span></td>
<td>Add To Project<br/><i>esri_geoprocessing_addToolboxFromFolderButton</i><br/>Add a toolbox to the project. The project saves a reference to the toolbox.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Define Projection<br/><i>esri_geoprocessing_cadDefineProjectionButton</i><br/>            Opens the GP Tool Define Projection to change the spatial reference of the CAD File<i></i></td>
</tr>
<tr>
<td></td> 
<td>Check Syntax...<br/><i>esri_geoprocessing_checkPythonToolboxSyntax</i><br/>Check the tools inside the toolbox for syntax errors<i></i></td>
</tr>
<tr>
<td></td> 
<td>Clear History<br/><i>esri_geoprocessing_clearToolHistory</i><br/>Clear the project Geoprocessing History.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Copy Python command<br/><i>esri_geoprocessing_copy_snippetHistory</i><br/>Copy Python code that executes the tool to the clipboard.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Customize...<br/><i>esri_geoprocessing_CustomizeGalleryButton</i><br/>Add groups, reorder, or remove the tools in the Analysis gallery.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Decrypt...<br/><i>esri_geoprocessing_decryptPyt</i><i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteTool"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_geoprocessing_deleteTool</i><br/>Delete the tool from the toolbox. The tool is permanently deleted.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteToolbox"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_geoprocessing_deleteToolbox</i><br/>Delete the toolbox. The toolbox is permanently deleted.<br/>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_deleteToolset"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_geoprocessing_deleteToolset</i><br/>Delete the toolset from the toolbox. The toolset and all of the tools it contains are permanently deleted.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_editCopy"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_geoprocessing_editCopy</i><br/>            Copy the selected tool.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Edit<br/><i>esri_geoprocessing_editPythonToolbox</i><br/>Edit Python toolbox<i></i></td>
</tr>
<tr>
<td></td> 
<td>Edit<br/><i>esri_geoprocessing_editTool</i><br/>        Edit the source of the tool.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_editToolboxProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_geoprocessing_editToolboxProperties</i><br/>        Show properties for the toolbox.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_editToolProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_geoprocessing_editToolProperties</i><br/>        Show properties for the tool.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Encrypt...<br/><i>esri_geoprocessing_encryptPyt</i><i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_environmentsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td>
<td>Environments<br/><i>esri_geoprocessing_environmentsButton</i><br/>Specify the environment settings that geoprocessing tools should use.These settings apply to all geoprocessing tools that honor the environment settings. Environments set here are saved with the project.Common environments include: extent, output coordinate system, cell size, and raster analysis mask.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_exportDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportFeatures32.png"></span></td>
<td>Export Features<br/><i>esri_geoprocessing_exportDataButton</i><br/>Convert a shapefile or geodatabase feature class to a shapefile or geodatabase feature class.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Clear Progress<br/><i>esri_geoprocessing_HideMainProgressor</i><br/>        Clear Progress from the Geoprocessing pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_importSymbologyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerImportSymbology32.png"></span></td>
<td>Import<br/><i>esri_geoprocessing_importSymbologyButton</i><br/>            Import symbology from another layer.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_ItemUnpackOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericAdd16.png"></span></td>
<td>Add To Project<br/><i>esri_geoprocessing_ItemUnpackOpenButton</i><br/>            Unpack a geoprocessing package and add its contents to the project. Future changes to or downloads of the package are not reflected in the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_modelBuilderButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td>
<td>ModelBuilder<br/><i>esri_geoprocessing_modelBuilderButton</i><br/>Create a new blank geoprocessing model and open it in ModelBuilder.A model is a geoprocessing workflow represented as a diagram that strings together a sequence of tools, using the output of one tool as the input to another tool. You create, edit, and manage models in ModelBuilder.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_newPythonToolboxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxPythonNew32.png"></span></td>
<td>New Python Toolbox<br/><i>esri_geoprocessing_newPythonToolboxButton</i><br/>            Create a new Python toolbox on the local computer or a shared folder on the network. The project saves a reference to the toolbox.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_newSelectionLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionLayerCreate32.png"></span></td>
<td>New Selection Layer<br/><i>esri_geoprocessing_newSelectionLayerButton</i><br/>Copy selected features to a new layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_newToolboxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolboxNew32.png"></span></td>
<td>New Toolbox<br/><i>esri_geoprocessing_newToolboxButton</i><br/>Create a new toolbox on the local computer or a shared folder on the network, or in a geodatabase. The project saves a reference to the toolbox.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Geoprocessing Options<br/><i>esri_geoprocessing_openGPOptionsButton</i><br/>        Set geoprocessing options.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Open<br/><i>esri_geoprocessing_openTool</i><br/>Open the tool.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Open<br/><i>esri_geoprocessing_openToolHistory</i><br/>Open the tool with the same parameters and settings that were previously used.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_pasteTool"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_geoprocessing_pasteTool</i><br/>Paste the copied tool into the toolbox.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Clear<br/><i>esri_geoprocessing_ProjectItem_Tool_clear</i><i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_ProjectItem_Toolbox_remove"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_geoprocessing_ProjectItem_Toolbox_remove</i><br/>        Remove the toolbox from the project. The project's reference to the toolbox is removed. The toolbox is not deleted.<br/>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_pythonButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow32.png"></span></td>
<td>Python<br/><i>esri_geoprocessing_pythonButton</i><br/>Show the Python window.A Python command line is available in this pane. You can execute geoprocessing tools, ArcPy functions, and any other Python functionality.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_rasterSelectByAttributeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>By Attributes<br/><i>esri_geoprocessing_rasterSelectByAttributeButton</i><br/>            Select features by their attribute values.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_removeErrorsFromToolHistory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove Items With Errors<br/><i>esri_geoprocessing_removeErrorsFromToolHistory</i><br/>Remove entries from the project Geoprocessing History which did not complete successfully.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_removeFromFavorities"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_geoprocessing_removeFromFavorities</i><br/>        Remove the tool from Favorites.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_removeFromGallery"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_geoprocessing_removeFromGallery</i><br/>        Remove the tool from the Analysis gallery.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_removeToolHistory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_geoprocessing_removeToolHistory</i><br/>Remove from the project Geoprocessing History.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Run<br/><i>esri_geoprocessing_runToolFromHistory</i><br/>Re-run the tool with the same parameters and settings that were previously used.<i></i></td>
</tr>
<tr>
<td></td> 
<td>10.0 Toolbox...<br/><i>esri_geoprocessing_saveAsToolbox100</i><br/>            Save as a toolbox that you can use in ArcGIS 10.0 and later releases. This version of toolbox can also be used in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td></td> 
<td>10.1/10.2 Toolbox...<br/><i>esri_geoprocessing_saveAsToolbox102</i><br/>            Save as a toolbox that you can use in ArcGIS 10.1, 10.2, and later releases. This version of toolbox can also be used in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td></td> 
<td>10.3 Toolbox...<br/><i>esri_geoprocessing_saveAsToolbox103</i><br/>            Save as a toolbox that you can use in ArcGIS 10.3 and later releases. This version of toolbox can also be used in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td></td> 
<td>10.4 Toolbox...<br/><i>esri_geoprocessing_saveAsToolbox104</i><br/>            Save as a toolbox that you can use in ArcGIS 10.4 and later releases. This version of toolbox can also be used in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td></td> 
<td>10.5 Toolbox...<br/><i>esri_geoprocessing_saveAsToolbox105</i><br/>                        Save as a toolbox that you can use in ArcGIS 10.5 and later releases. This version of toolbox can also be used in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByAttributeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br/><i>esri_geoprocessing_selectByAttributeButton</i><br/>Select features by their attribute values.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByAttributeTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByAttributes32.png"></span></td>
<td>Select By Attributes<br/><i>esri_geoprocessing_selectByAttributeTableButton</i><br/>Select rows by constructing an attribute query.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_selectByLocationButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectByLocation32.png"></span></td>
<td>Select By Location<br/><i>esri_geoprocessing_selectByLocationButton</i><br/>Select features using the location of features in another layer.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_sendToPythonWindow"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingPythonWindowShow16.png"></span></td>
<td>Send To Python Window<br/><i>esri_geoprocessing_sendToPythonWindow</i><br/>Send Python code that executes the tool to the Python Window.<i></i></td>
</tr>
<tr>
<td></td> 
<td>View Details<br/><i>esri_geoprocessing_showResult</i><br/>Open a window to display the details of a geoprocessing history item.<i></i></td>
</tr>
<tr>
<td></td> 
<td>History<br/><i>esri_geoprocessing_showToolHistory</i><br/>        The geoprocessing tools you run are logged, and the list of tools is saved with your project Geoprocessing History. You can view detailed information about each tool that was run and reopen them with the same settings you previously used.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_spatialJoinsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSpatialJoin32.png"></span></td>
<td>Spatial Join<br/><i>esri_geoprocessing_spatialJoinsButton</i><br/>Create a spatial join. Joins attributes from one feature to another based on the spatial relationship.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableAddField32.png"></span></td>
<td>New<br/><i>esri_geoprocessing_tableAddFieldButton</i><br/>Create a new field in this table.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddGeometryAttributesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CalculateGeometry32.png"></span></td>
<td>New Geometry Attributes<br/><i>esri_geoprocessing_tableAddGeometryAttributesButton</i><br/>Create new attribute fields for the input features representing the spatial or geometric characteristics and location of each feature, such as length or area and x-, y-, z-, and m-coordinates.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddJoinButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsAdd16.png"></span></td>
<td>Add Join<br/><i>esri_geoprocessing_tableAddJoinButton</i><br/>Join data to this layer or standalone table based on a common attribute.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableAddRelateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesAdd16.png"></span></td>
<td>Add Relate<br/><i>esri_geoprocessing_tableAddRelateButton</i><br/>Relate data to this layer or standalone table based on a common attribute. Unlike a join, a relate does not append data to the layer or standalone table.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableCalculateFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableCalculateField32.png"></span></td>
<td>Calculate Field<br/><i>esri_geoprocessing_tableCalculateFieldButton</i><br/>Set the values of this field by specifying a calculation expression. If any of the rows in the table are currently selected, only the values of the selected rows will be calculated.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableDeleteFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDeleteField32.png"></span></td>
<td>Delete<br/><i>esri_geoprocessing_tableDeleteFieldButton</i><br/>Delete a field from this table.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableDisplayXYDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddXYEvent32.png"></span></td>
<td>Display XY Data<br/><i>esri_geoprocessing_tableDisplayXYDataButton</i><br/>Adds a new map layer based on XY events from the highlighted table.<br/>Condition: <i>esri_mapping_singleStandaloneTableSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableExportTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportTable32.png"></span></td>
<td>Export Table<br/><i>esri_geoprocessing_tableExportTableButton</i><br/>Export current table to new table.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableGeocodeAddresses"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator16.png"></span></td>
<td>Geocode Table<br/><i>esri_geoprocessing_tableGeocodeAddresses</i><br/>            Geocode the selected table of addresses.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveAllJoinsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove All Joins<br/><i>esri_geoprocessing_tableRemoveAllJoinsButton</i><br/>Remove all joined data from the current table.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveAllRelatesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove All Relates<br/><i>esri_geoprocessing_tableRemoveAllRelatesButton</i><br/>Remove all relates from the current table.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveJoinButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableJoinsRemove16.png"></span></td>
<td>Remove Join<br/><i>esri_geoprocessing_tableRemoveJoinButton</i><br/>Remove joined data from the current table.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableRemoveRelateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableRelatesRemove16.png"></span></td>
<td>Remove Relate<br/><i>esri_geoprocessing_tableRemoveRelateButton</i><br/>Remove the relate from the current table.<br/>Condition: <i>esri_mapping_SubtypeValueLayerNotSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_tableSummarizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSummary32.png"></span></td>
<td>Summarize<br/><i>esri_geoprocessing_tableSummarizeButton</i><br/>Create a summary table grouped by the values in the current field. If any of the rows in the table are currently selected, only the values of the selected rows will be calculated.<i></i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_Toolbox_MakeDefaultButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericHome_B_16.png"></span></td>
<td>Make Default<br/><i>esri_geoprocessing_Toolbox_MakeDefaultButton</i><br/>        Make this toolbox the default toolbox for the project that is currently open.<br/>Condition: <i>esri_projectItem_DefaultToolboxSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_geoprocessing_toolsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingToolbox32.png"></span></td>
<td>Tools<br/><i>esri_geoprocessing_toolsButton</i><br/>Show the Geoprocessing pane.You can search for a specific tool, see a list of favorite and recently run tools, and explore all tools and toolboxes that are included in ArcGIS Pro.<i></i></td>
</tr>
<tr>
<td></td> 
<td>More Tools...<br/><i>esri_geoprocessing_toolsButtonFromGallery</i><br/>Show the Geoprocessing pane.You can search for a specific tool, see a list of favorite and recently run tools, and explore all tools and toolboxes that are included in ArcGIS.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_AddSubGroup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td>
<td>Create Group<br/><i>esri_modelbuilder_AddSubGroup</i><br/>            Adds a new Group to the current Group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Add To Display<br/><i>esri_modelBuilder_addToDisplayOffButton</i><br/>            Add To Display adds the element to the map when the Model runs.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelBuilder_addToDisplayOnButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Add To Display<br/><i>esri_modelBuilder_addToDisplayOnButton</i><br/>          Remove From Display.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_autoLayoutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td>
<td>Auto Layout<br/><i>esri_modelbuilder_autoLayoutButton</i><br/>            Automatically arrange the elements in a model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_AutoLayoutGroup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAutoLayout32.png"></span></td>
<td>Auto Layout<br/><i>esri_modelbuilder_AutoLayoutGroup</i><br/>            AutoLayout the Group elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_calculateValueButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Calculate Value<br/><i>esri_modelbuilder_calculateValueButton</i><br/>            Returns a value based on a specified Python expression.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_collectValuesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Collect Values<br/><i>esri_modelbuilder_collectValuesButton</i><br/>            Collects output values of an iterator, or converts a list of multivalues into a single value.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_copyElementButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_modelbuilder_copyElementButton</i><br/>            Copy selected model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_copyElementsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy<br/><i>esri_modelbuilder_copyElementsButton</i><br/>            Copy selected model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_createElementLabelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Create Label<br/><i>esri_modelbuilder_createElementLabelButton</i><br/>            Create label.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_createLabelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Create Label<br/><i>esri_modelbuilder_createLabelButton</i><br/>            Add and link a label to a model element. The label will move with the element.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_createModelLabelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapRibbonLabeling32.png"></span></td>
<td>Label<br/><i>esri_modelbuilder_createModelLabelButton</i><br/>            Add a free-standing label to the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_createModelVariableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td>
<td>Variable<br/><i>esri_modelbuilder_createModelVariableButton</i><br/>            Variables are names that store values which can be changed. These values can be layers, dataset paths, numbers, strings, or many other things.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_createVariableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderVariable32.png"></span></td>
<td>Create Variable...<br/><i>esri_modelbuilder_createVariableButton</i><br/>            Variables are names that store values which can be changed. These values can be layers, dataset paths, numbers, strings, or many other things.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_cutConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_modelbuilder_cutConnectionButton</i><br/>            Cut selected connections.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_cutElementButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_modelbuilder_cutElementButton</i><br/>            Cut selected model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_cutElementsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut32.png"></span></td>
<td>Cut<br/><i>esri_modelbuilder_cutElementsButton</i><br/>            Cut selected model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_dissolveGroup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td>
<td>UnGroup<br/><i>esri_modelbuilder_dissolveGroup</i><br/>            Takes the Group and removes all members from the group and deletes the group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Edit...<br/><i>esri_modelbuilder_editProcessToolButton</i><br/>            Open model element. If the element is a tool, the tool dialog is opened. If it is a variable, open the variable control to change the value assigned to the variable.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelBuilder_editToolProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br/><i>esri_modelBuilder_editToolProperties</i><br/>            Open model tool properties<i></i></td>
</tr>
<tr>
<td></td> 
<td>Messages...<br/><i>esri_modelbuilder_elementMessagesButton</i><br/>            View tool messages.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_environmentsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingEnvironmentSettings32.png"></span></td>
<td>Environments<br/><i>esri_modelbuilder_environmentsButton</i><br/>            Specify the environment settings geoprocessing tools should use.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_exportGroupToModel"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td>
<td>Save as Model<br/><i>esri_modelbuilder_exportGroupToModel</i><br/>            Takes the Group and all dependent elments and creates a submodel out of the group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_exportImageButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingModel32.png"></span></td>
<td>Export Image<br/><i>esri_modelbuilder_exportImageButton</i><br/>            Export model to image.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_exportReportButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingTextSymbolTabFormatting32.png"></span></td>
<td>Export Report<br/><i>esri_modelbuilder_exportReportButton</i><br/>            Export model to report.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_exportScriptButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeoprocessingScript32.png"></span></td>
<td>Export Script<br/><i>esri_modelbuilder_exportScriptButton</i><br/>            Export model to script.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_fitToWindowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td>
<td>Fit To Window<br/><i>esri_modelbuilder_fitToWindowButton</i><br/>            Fit model diagram to window so you can see all model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_getFieldValueButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Get Field Value<br/><i>esri_modelbuilder_getFieldValueButton</i><br/>            Gets the value of the first row of a table for the specified field.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_groupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderGroup32.png"></span></td>
<td>Group<br/><i>esri_modelbuilder_groupButton</i><br/>            Add selected elements to a new group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Collapse All Groups<br/><i>esri_modelbuilder_groupCollapseAll</i><br/>            Collapses all groups in a Model<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Expand All Groups<br/><i>esri_modelbuilder_groupExpandAll</i><br/>            Expands all groups in a Model<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Coordinate System Is<br/><i>esri_modelbuilder_IfCoordinationSystemIsButton</i><br/>            Evaluates if the input data is projected to the specified coordinate system.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Data Exists<br/><i>esri_modelbuilder_IfDataExistsButton</i><br/>            Evaluates if the specified data exists in the workspace.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Data Type Is<br/><i>esri_modelbuilder_IfDataTypeIsButton</i><br/>            Evaluates if the input data matches the specified data type/s.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Feature Type Is<br/><i>esri_modelbuilder_IfFeatureTypeIsButton</i><br/>            Evaluates if the input data matches the specified feature type/s.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Field Exists<br/><i>esri_modelbuilder_IfFieldExistsButton</i><br/>            Evaluates if the input data has the specified field/s.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Field Value Is<br/><i>esri_modelbuilder_IfFieldValueIsButton</i><br/>            Evaluates if the value of a field matches a specified value or evaluates if the two fields in the same data have any matching values.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Row Count Is<br/><i>esri_modelbuilder_IfRowCountIsButton</i><br/>            Evaluates if the row count of the input data matches a specified value.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Selection Exists<br/><i>esri_modelbuilder_IfSelectionExistsButton</i><br/>            Evaluates if the data has a selection and if selected records count matches a specified value.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>If Spatial Relationship Exists<br/><i>esri_modelbuilder_IfSpatialRelationshipExistsButton</i><br/>            Evaluates if the inputs are spatially related based on a specified spatial relationship.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateConditionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>While<br/><i>esri_modelbuilder_iterateConditionButton</i><br/>            Works exactly like 'while' in any scripting/programming language, executing "while" a condition is true or false for the input or set of inputs.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateCountButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>For<br/><i>esri_modelbuilder_iterateCountButton</i><br/>            Iterates over a starting and ending value by a given value. It works exactly like For in any scripting/programming language, executing through a set number of items.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateDatasetsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Datasets<br/><i>esri_modelbuilder_iterateDatasetsButton</i><br/>            Iterates over datasets in a Workspace or Feature Dataset.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFeatureClassesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Feature Classes<br/><i>esri_modelbuilder_iterateFeatureClassesButton</i><br/>            Iterates over feature classes in a Workspace or Feature Dataset.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFeatureSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Feature Selection<br/><i>esri_modelbuilder_iterateFeatureSelectionButton</i><br/>            Iterates over features in a feature class.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFieldValuesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Field Value<br/><i>esri_modelbuilder_iterateFieldValuesButton</i><br/>            Iterates over each value in a field.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateFilesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Files<br/><i>esri_modelbuilder_iterateFilesButton</i><br/>            Iterates over files in a folder.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateMultivalueButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Multivalue<br/><i>esri_modelbuilder_iterateMultivalueButton</i><br/>            Iterates over a list of values.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateRastersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Rasters<br/><i>esri_modelbuilder_iterateRastersButton</i><br/>            Iterates over rasters in a Workspace or a Raster Catalog.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateRowSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Row Selection<br/><i>esri_modelbuilder_iterateRowSelectionButton</i><br/>            Iterates over rows in a table.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateTablesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Tables<br/><i>esri_modelbuilder_iterateTablesButton</i><br/>            Iterates over tables in a workspace.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_iterateWorkspacesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderIterator32.png"></span></td>
<td>Iterate Workspaces<br/><i>esri_modelbuilder_iterateWorkspacesButton</i><br/>            Iterates over workspaces in a folder.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextBoldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolBold16.png"></span></td>
<td>Bold<br/><i>esri_modelbuilder_labelTextBoldButton</i><br/>              Apply bold formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextCenterJustification"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignHorizontalCenter16.png"></span></td>
<td>Center<br/><i>esri_modelbuilder_labelTextCenterJustification</i><br/>            Apply Center Justification formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextDecreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br/><i>esri_modelbuilder_labelTextDecreaseSizeButton</i><br/>              Decrease the font size of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextILeftJustification"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignLeft16.png"></span></td>
<td>Left<br/><i>esri_modelbuilder_labelTextILeftJustification</i><br/>            Apply Left Justification formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextIncreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br/><i>esri_modelbuilder_labelTextIncreaseSizeButton</i><br/>              Increase the font size of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextItalicButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolItalic16.png"></span></td>
<td>Italics<br/><i>esri_modelbuilder_labelTextItalicButton</i><br/>              Apply italic formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextRightJustification"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolTextAlignRight16.png"></span></td>
<td>Right<br/><i>esri_modelbuilder_labelTextRightJustification</i><br/>            Apply Right Justification formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_labelTextUnderlineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolUnderline16.png"></span></td>
<td>Underline<br/><i>esri_modelbuilder_labelTextUnderlineButton</i><br/>              Apply underline formatting to the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_lockButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockNoColor16.png"></span></td>
<td>Lock<br/><i>esri_modelbuilder_lockButton</i><br/>            Locks element from being affected by Auto-Layout.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_mergeBranchButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddMergeBranch32.png"></span></td>
<td>Merge Branch<br/><i>esri_modelbuilder_mergeBranchButton</i><br/>            Merges two or more logical branches into a single output.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_NewModelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderNewModel32.png"></span></td>
<td>New<br/><i>esri_modelbuilder_NewModelButton</i><br/>            Create a new blank geoprocessing model.            A model is a geoprocessing workflow represented as a diagram that strings together a sequence of tools, using the output of one tool as the input to another tool. You create, edit, and manage models in ModelBuilder.<i></i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_nextExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next<br/><i>esri_modelbuilder_nextExtentButton</i><br/>            Go to next extent.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Open...<br/><i>esri_modelbuilder_openElementButton</i><br/>            Open model element. If the element is a tool, the tool dialog is opened. If it is a variable, open the variable control to change the value assigned to the variable.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_panButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td>
<td>Pan<br/><i>esri_modelbuilder_panButton</i><br/>            Pan in the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_parameterOffButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Parameter<br/><i>esri_modelbuilder_parameterOffButton</i><br/>              Remove model parameter.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Parameter<br/><i>esri_modelbuilder_parameterOnButton</i><br/>            Make model parameter. Model parameters are displayed when the model is opened as a geoprocessing tool. Make an output a parameter so that it is added to the map when the tool runs.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_parsePathButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Parse Path<br/><i>esri_modelbuilder_parsePathButton</i><br/>            Parses the input into its file, path, name, or extension. The output can be used as in-line variables in the output name of other tools.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_pasteElementsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_modelbuilder_pasteElementsButton</i><br/>            Paste the cut or copied model elements.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_prevExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous<br/><i>esri_modelbuilder_prevExtentButton</i><br/>            Go to previous extent.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Rename<br/><i>esri_modelbuilder_renameElementButton</i><br/>            Rename model element.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Rename<br/><i>esri_modelbuilder_renameGroup</i><br/>            Rename the Group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td></td> 
<td>Report<br/><i>esri_modelbuilder_reportViewButton</i><br/>            Show ModelBuilder Report.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_runModelButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Run<br/><i>esri_modelbuilder_runModelButton</i><br/>            Run all ready-to-run processes in the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_runProcessButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Run<br/><i>esri_modelbuilder_runProcessButton</i><br/>            Run model up to this process.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_saveAsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save As<br/><i>esri_modelbuilder_saveAsButton</i><br/>            Save the model with a new name and new location.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_saveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericSave32.png"></span></td>
<td>Save<br/><i>esri_modelbuilder_saveButton</i><br/>            Save the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_selectAllButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td>
<td>Select All<br/><i>esri_modelbuilder_selectAllButton</i><br/>            Select All model elements<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_selectAllGroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll16.png"></span></td>
<td>Select All<br/><i>esri_modelbuilder_selectAllGroupButton</i><br/>            Select All group items<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_selectButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderSelect16.png"></span></td>
<td>Select<br/><i>esri_modelbuilder_selectButton</i><br/>            Select and move model elements, and make connections.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_selectDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddModelOnlyTools32.png"></span></td>
<td>Select Data<br/><i>esri_modelbuilder_selectDataButton</i><br/>            Selects data in a parent data element such as a folder, geodatabase, feature dataset, or coverage.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_stopButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderAddStop32.png"></span></td>
<td>Stop<br/><i>esri_modelbuilder_stopButton</i><br/>            Stops iteration if all the input values meet the specified conditon of either True or False. It is functionally similar to While iterator but is useful to stop a model if there is one While iterator in a model and no additional iterators can be added.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_ungroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderUngroup32.png"></span></td>
<td>UnGroup<br/><i>esri_modelbuilder_ungroupButton</i><br/>            Remove all elements from the selected group.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_unlockButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUnLockNoColor16.png"></span></td>
<td>Unlock<br/><i>esri_modelbuilder_unlockButton</i><br/>            Unlocks element so it can participate in Auto-Layout.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_validateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Validate<br/><i>esri_modelbuilder_validateButton</i><br/>            Verify all data elements and parameter values are valid.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_zoomInButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Zoom in<br/><i>esri_modelbuilder_zoomInButton</i><br/>            Zoom in on the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
<tr>
<td><span title="esri_modelbuilder_zoomOutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Zoom out<br/><i>esri_modelbuilder_zoomOutButton</i><br/>            Zoom out from the model.<br/>Condition: <i>esri_geoprocessing_modelBuilderPane</i></td>
</tr>
</table>
<h4><a id="layouts">Layouts</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_layouts_activateMap"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ActivateMapFrame32.png"></span></td>
<td>Activate<br/><i>esri_layouts_activateMap</i><br/>Activate the map frame to navigate and interact with the map.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add Guide<br/><i>esri_layouts_addGuide</i><br/>            Add a snapping guide to your layout at the location you clicked.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Add Guides...<br/><i>esri_layouts_addGuides</i><br/>            Add multiple snapping guides to your layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_addToSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodAdd16.png"></span></td>
<td>Add to Current Selection<br/><i>esri_layouts_addToSelectionButton</i><br/>Add to the current selection when interactively selecting elements.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignBottom"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignBottom16.png"></span></td>
<td>Align Bottom<br/><i>esri_layouts_alignBottom</i><br/>            Align the selected element(s) to the bottom.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignCenter"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignCenter16.png"></span></td>
<td>Align Center<br/><i>esri_layouts_alignCenter</i><br/>            Align the selected element(s) to the horizontal center.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignLeft"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignLeft16.png"></span></td>
<td>Align Left<br/><i>esri_layouts_alignLeft</i><br/>            Align the selected element(s) to the left.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignMiddle"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignMiddle16.png"></span></td>
<td>Align Middle<br/><i>esri_layouts_alignMiddle</i><br/>            Align the selected element(s) to the vertical center.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignRight"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignRight16.png"></span></td>
<td>Align Right<br/><i>esri_layouts_alignRight</i><br/>            Align the selected element(s) to the right.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_alignTop"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementAlignTop16.png"></span></td>
<td>Align Top<br/><i>esri_layouts_alignTop</i><br/>            Align the selected element(s) to the top.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Align to Page<br/><i>esri_layouts_alignToPage</i><br/>            Align selected elements relative to the page.  (Uncheck to align elements relative to each other).<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_andSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodSelect16.png"></span></td>
<td>Select From Current Selection<br/><i>esri_layouts_andSelectionButton</i><br/>Select from the current selection when interactively selectingc elements.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_backgroundStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_backgroundStyleButton</i><br/>            Choose the symbol for the background of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_borderStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_borderStyleButton</i><br/>            Choose the symbol for the borders of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_chartOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Generic_Chart32.png"></span></td>
<td>Open<br/><i>esri_layouts_chartOpenButton</i><br/>            Open the chart pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_clearSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutClearSelected32.png"></span></td>
<td>Clear Selection<br/><i>esri_layouts_clearSelectionButton</i><br/>Deselect all currently selected elements on the layout.<br/>Condition: <i>esri_layouts_selectedElementsCondition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_colorNullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Fill Color<br/><i>esri_layouts_colorNullButton</i><br/>Set the selected elements to have no fill color.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_colorSelectorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br/><i>esri_layouts_colorSelectorButton</i><br/>Choose the fill color of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_ConvertToGraphicsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutConvertToGraphics16.png"></span></td>
<td>Convert To Graphics<br/><i>esri_layouts_ConvertToGraphicsButton</i><br/>Convert the selected elements to simple graphics.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_createNewSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodNew16.png"></span></td>
<td>Create New Selection<br/><i>esri_layouts_createNewSelectionButton</i><br/>Create a new selection when interactively selecting elements.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Custom page size...<br/><i>esri_layouts_customNewLayoutButton</i><br/>Create a new layout using a custom page size.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Custom page size...<br/><i>esri_layouts_customPageSizeButton</i><br/>Set a custom page size.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Select page from printer...<br/><i>esri_layouts_customPageSizeFromPrinter</i><br/>Copy page size from a printer.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_deactivateMap"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutUnfocusDataFrame32.png"></span></td>
<td>Close Activation<br/><i>esri_layouts_deactivateMap</i><br/>Deactivate the map frame and restore the layout tools.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultLineStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultLineStyleButton</i><br/>            Choose the default line symbol.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultMapGridStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultMapGridStyleButton</i><br/>            Choose the default grid.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultMeterReferenceStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultMeterReferenceStyleButton</i><br/>            Choose the default meter reference guide.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultNorthArrowStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultNorthArrowStyleButton</i><br/>            Choose the default north arrow.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultPointStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultPointStyleButton</i><br/>            Choose the default point symbol.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultPolygonStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultPolygonStyleButton</i><br/>            Choose the default polygon symbol.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultScaleBarStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultScaleBarStyleButton</i><br/>            Choose the default scale bar.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defaultTextStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_defaultTextStyleButton</i><br/>            Choose the default text symbol for new text elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_defineSeries"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeries32.png"></span></td>
<td>Map Series<br/><i>esri_layouts_defineSeries</i><br/>            Define a map series on the layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_distributeHorizontally"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeHorizontally16.png"></span></td>
<td>Distribute Horizontally<br/><i>esri_layouts_distributeHorizontally</i><br/>            Space the selected elements equally in the horizontal direction.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_distributeVertically"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementDistributeVertically16.png"></span></td>
<td>Distribute Vertically<br/><i>esri_layouts_distributeVertically</i><br/>            Space the selected elements equally in the vertical direction.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_editTextButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Edit Text<br/><i>esri_layouts_editTextButton</i><br/>            Edit the text of the selected element.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_exportMapSeries"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport16.png"></span></td>
<td>Export to File...<br/><i>esri_layouts_exportMapSeries</i><br/>            Export the selected Map Series.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_groupSelectedElementsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementGroup16.png"></span></td>
<td>Group<br/><i>esri_layouts_groupSelectedElementsButton</i><br/>Group the selected elements.<br/>Condition: <i>esri_layouts_canGroupElementsCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Import a layout file...<br/><i>esri_layouts_importLayoutFile</i><br/>            A layout stored in an ArcGIS Pro layout file is added to the project and opened. A copy of the layout is added to the project. Future changes to the layout file are not reflected in the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_layoutPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_layouts_layoutPropertiesButton</i><br/>            Show the properties for the layout.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_lineStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_lineStyleButton</i><br/>            Choose the line symbol for the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_mapGridStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_mapGridStyleButton</i><br/>            Choose the grid.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_mapOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td>
<td>Open<br/><i>esri_layouts_mapOpenButton</i><br/>            Open the map pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_mapSeriesPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_layouts_mapSeriesPropertiesButton</i><br/>            Show the properties for the map series.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_mapSeriesRefreshButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapSeriesRefresh32.png"></span></td>
<td>Refresh<br/><i>esri_layouts_mapSeriesRefreshButton</i><br/>            Refresh the map series when the related map data changes.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_meterReferenceStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_meterReferenceStyleButton</i><br/>            Choose the meter reference guide.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_navigateContext"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td>
<td>Navigate<br/><i>esri_layouts_navigateContext</i><br/>            Navigate the layout using the mouse.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_newExtentIndicatorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Insert_Extent_Indicator16.png"></span></td>
<td>Extent Indicator<br/><i>esri_layouts_newExtentIndicatorButton</i><br/>            Create a new extent indicator on the default map frame.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_newMapFrameButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrameNew32.png"></span></td>
<td>Map Frame<br/><i>esri_layouts_newMapFrameButton</i><br/>Create a new map frame on the layout.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Meter Reference<br/><i>esri_layouts_newMeterReferenceButton</i><br/>            Create a meter reference guide on the layout.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_newNorthArrowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NorthArrow32.png"></span></td>
<td>North Arrow<br/><i>esri_layouts_newNorthArrowButton</i><br/>Create a north arrow on the layout.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_newScaleBarButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ScaleBar32.png"></span></td>
<td>Scale Bar<br/><i>esri_layouts_newScaleBarButton</i><br/>Create a new scale bar on the layout.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_northArrowStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_northArrowStyleButton</i><br/>            Choose the north arrow.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Selection<br/><i>esri_layouts_openSelectionSettings</i><br/>Set options for selecting elements.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Import web map or print web map...<br/><i>esri_layouts_openWebMapFromFileButton</i><br/>            Imports a new layout or map from a .WebMap file. For internal testing only.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_outlineColorNullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Outline Color<br/><i>esri_layouts_outlineColorNullButton</i><br/>Set the selected elements to have no outline color.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_outlineColorSelectorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br/><i>esri_layouts_outlineColorSelectorButton</i><br/>Choose the outline color of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageFixedZoomInButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomIn16.png"></span></td>
<td>Fixed Zoom In<br/><i>esri_layouts_pageFixedZoomInButton</i><br/>Zoom in a fixed distance.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageFixedZoomOutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutFixedZoomOut16.png"></span></td>
<td>Fixed Zoom Out<br/><i>esri_layouts_pageFixedZoomOutButton</i><br/>Zoom out a fixed distance.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageNavigate"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td>
<td>Navigate to page<br/><i>esri_layouts_pageNavigate</i><br/>            Navigate to the selected map series page.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageNavigateButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNavigateTool32.png"></span></td>
<td>Navigate<br/><i>esri_layouts_pageNavigateButton</i><br/>            Navigate the layout using the mouse.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageNextExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomNextExtent16.png"></span></td>
<td>Next Extent<br/><i>esri_layouts_pageNextExtentButton</i><br/>Go to the next extent.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pagePrevExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPreviousExtent16.png"></span></td>
<td>Previous Extent<br/><i>esri_layouts_pagePrevExtentButton</i><br/>Go to the previous extent.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageZoom100PercentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomTo100Percent16.png"></span></td>
<td>Zoom 100%<br/><i>esri_layouts_pageZoom100PercentButton</i><br/>Zoom to display elements at their actual size.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageZoomFullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomWholePage16.png"></span></td>
<td>Zoom to Page<br/><i>esri_layouts_pageZoomFullButton</i><br/>Zoom to the full extent of the layout.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageZoomPageWidthButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutZoomPageWidth16.png"></span></td>
<td>Page Width<br/><i>esri_layouts_pageZoomPageWidthButton</i><br/>Zoom to the width of the page.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pageZoomToSelected"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementsZoomToSelected16.png"></span></td>
<td>Zoom To Selected<br/><i>esri_layouts_pageZoomToSelected</i><br/>            Zoom to the extent of the selected elements.<br/>Condition: <i>esri_layouts_selectedElementsCondition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_pointStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_pointStyleButton</i><br/>            Choose the point symbol for the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_polygonStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_polygonStyleButton</i><br/>            Choose the polygon symbol for the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectContainer_ImportPAGX"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br/><i>esri_layouts_projectContainer_ImportPAGX</i><i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectContainer_NewLayout"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutNew16.png"></span></td>
<td>New Layout<br/><i>esri_layouts_projectContainer_NewLayout</i><br/>Create a new layout and add it to the project. The new layout is saved within the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectItem_ExportLayout"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td>
<td>Export to File...<br/><i>esri_layouts_projectItem_ExportLayout</i><br/>            Export the layout to a file on disk.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectItem_LayoutProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_layouts_projectItem_LayoutProperties</i><br/>            View the properties of the layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectItem_OpenLayoutView"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layout16.png"></span></td>
<td>Open<br/><i>esri_layouts_projectItem_OpenLayoutView</i><br/>            View the layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_projectItem_RemoveLayout"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_layouts_projectItem_RemoveLayout</i><br/>            Remove the layout from the project.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Remove All Guides<br/><i>esri_layouts_removeAllGuides</i><br/>            Remove all the snapping guides from your layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_removeExtentIndicatorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br/><i>esri_layouts_removeExtentIndicatorButton</i><br/>            Remove the extent indicator from the map frame.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_removeFromSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionMethodRemove16.png"></span></td>
<td>Remove From Current Selection<br/><i>esri_layouts_removeFromSelectionButton</i><br/>Remove from the current selection when interactively selecting elements.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_removeGridButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br/><i>esri_layouts_removeGridButton</i><br/>            Remove the grid from the map frame.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Remove Guide<br/><i>esri_layouts_removeGuide</i><br/>            Remove the snapping guide under the mouse.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_removeLegendItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br/><i>esri_layouts_removeLegendItemButton</i><br/>            Remove the legend item from the legend.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_removeTableFrameFieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Remove<br/><i>esri_layouts_removeTableFrameFieldButton</i><br/>            Remove the field from the table frame.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Create an empty map frame<br/><i>esri_layouts_reshapeMapFrameSource_Empty</i><br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Create a new map<br/><i>esri_layouts_reshapeMapFrameSource_New</i><br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Use selected map in project window<br/><i>esri_layouts_reshapeMapFrameSource_Project</i><br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Show properties after sketching<br/><i>esri_layouts_reshapeMapFrameSource_Properties</i><br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_layouts_saveAsDefaultLegendItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td>
<td>Save As Default<br/><i>esri_layouts_saveAsDefaultLegendItem</i><br/>            Save selected legend item as the default.  This style will be used when new layers are added to the legend.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_saveAsStyle"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylesFolderOpenState32.png"></span></td>
<td>Save to Style<br/><i>esri_layouts_saveAsStyle</i><br/>            Save the selected element to a style.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_scaleBarStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_scaleBarStyleButton</i><br/>            Choose the scale bar.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_selectAllButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectAll32.png"></span></td>
<td>Select All<br/><i>esri_layouts_selectAllButton</i><br/>Select all elements on the layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_selectContext"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayoutSelectTool32.png"></span></td>
<td>Select<br/><i>esri_layouts_selectContext</i><br/>            Select elements by clicking them or dragging a box around them.<br/>Condition: <i>esri_layouts_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Select page from printer...<br/><i>esri_layouts_selectPageFromPrinter</i><br/>Copy page size from a printer.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Set as Default<br/><i>esri_layouts_setDefaultSymbol</i><br/>Set as the default symbol.<br/>Condition: <i>esri_layouts_singleElementSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_shadowStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_shadowStyleButton</i><br/>            Choose the symbol for the shadows of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showBackgroundStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Background<br/><i>esri_layouts_showBackgroundStyleDockPaneButton</i><br/>            Format the background using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showBorderStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Border<br/><i>esri_layouts_showBorderStyleDockPaneButton</i><br/>            Format the border using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showElementDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br/><i>esri_layouts_showElementDockPaneButton</i><br/>            Show the Element pane.  Use this pane to access advanced properties and formatting controls for elements on the layout.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showElementDockPaneButtonForView"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Element<br/><i>esri_layouts_showElementDockPaneButtonForView</i><br/>            Show the Element pane. Use this pane to access advanced properties and formatting controls for elements on the layout.<br/>Condition: <i>esri_layouts_condition</i></td>
</tr>
<tr>
<td><span title="esri_layouts_showExtentIndicatorLeaderButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td>
<td>Show/Hide Leader<br/><i>esri_layouts_showExtentIndicatorLeaderButton</i><br/>            Show text leader.  Use the symbol callout to change appearance.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Guides<br/><i>esri_layouts_showHideGuides</i><br/>            Show or hide the guides.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Rulers<br/><i>esri_layouts_showHideRulers</i><br/>            Show or hide the rulers.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showLeader"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddLeader16.png"></span></td>
<td>Show/Hide Leader<br/><i>esri_layouts_showLeader</i><br/>            Show text leader.  Use the Text Symbol callout to change appearance.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showLineSymbolDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br/><i>esri_layouts_showLineSymbolDockPaneButton</i><br/>            Format the line symbol using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showMeterReferenceStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Meter Reference Guide<br/><i>esri_layouts_showMeterReferenceStyleDockPaneButton</i><br/>            Format the meter reference guide using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showNorthArrowStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format North Arrow<br/><i>esri_layouts_showNorthArrowStyleDockPaneButton</i><br/>            Format the north arrow using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showPointSymbolDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br/><i>esri_layouts_showPointSymbolDockPaneButton</i><br/>            Format the point symbol using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showPolygonSymbolDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Symbol<br/><i>esri_layouts_showPolygonSymbolDockPaneButton</i><br/>            Format the polygon symbol using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showScaleBarStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Scale Bar<br/><i>esri_layouts_showScaleBarStyleDockPaneButton</i><br/>            Format the scale bar using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showShadowStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Shadow<br/><i>esri_layouts_showShadowStyleDockPaneButton</i><br/>            Format the shadow using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showTextSymbolDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format Text Symbol<br/><i>esri_layouts_showTextSymbolDockPaneButton</i><br/>            Format the text symbol using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_showTopoNorthArrowStyleDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Format North Arrow<br/><i>esri_layouts_showTopoNorthArrowStyleDockPaneButton</i><br/>            Format the north arrow using the advanced formatting controls available on the Element pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_tableOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDBase32.png"></span></td>
<td>Open<br/><i>esri_layouts_tableOpenButton</i><br/>            Open the table pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_textColorNullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EmptyColor32.png"></span></td>
<td>No Text Color<br/><i>esri_layouts_textColorNullButton</i><br/>Set the selected elements to have no text color.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_textColorSelectorButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>More Colors...<br/><i>esri_layouts_textColorSelectorButton</i><br/>Choose the text color of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_textStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More...<br/><i>esri_layouts_textStyleButton</i><br/>            Choose the text symbol for the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_textSymbolDecreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br/><i>esri_layouts_textSymbolDecreaseSizeButton</i><br/>Decrease the font size of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_textSymbolIncreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br/><i>esri_layouts_textSymbolIncreaseSizeButton</i><br/>Increase the font size of the selected elements.<i></i></td>
</tr>
<tr>
<td><span title="esri_layouts_ungroupSelectedElementsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementUnGroup16.png"></span></td>
<td>Ungroup<br/><i>esri_layouts_ungroupSelectedElementsButton</i><br/>Ungroup the selected elements.<br/>Condition: <i>esri_layouts_selectedGroupElementsCondition</i></td>
</tr>
<tr>
<td><span title="esri_reports_addAvgStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Average<br/><i>esri_reports_addAvgStatisticButton</i><br/>            Add average text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addCountStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Count<br/><i>esri_reports_addCountStatisticButton</i><br/>            Add count text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addGroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Insert group<br/><i>esri_reports_addGroupButton</i><br/>            Insert group.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addMaxStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Max<br/><i>esri_reports_addMaxStatisticButton</i><br/>            Add max text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addMinStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Min<br/><i>esri_reports_addMinStatisticButton</i><br/>            Add min text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addStdDevStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Standard Deviation<br/><i>esri_reports_addStdDevStatisticButton</i><br/>            Add standard deviation text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_addSumStatisticButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Sum<br/><i>esri_reports_addSumStatisticButton</i><br/>            Add sum text control.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_importReportFile"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import a report file...<br/><i>esri_reports_importReportFile</i><br/>            A report stored in an ArcGIS Pro report file is added to the project and opened. A copy of the report is added to the project. Future changes to the report file are not reflected in the project.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Create Report<br/><i>esri_reports_newLayerReport</i><br/>            Create a new report for the layer and add it to the project. The new report is saved within the project.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Create Report<br/><i>esri_reports_newStandaloneTableReport</i><br/>            Create a new report for the standalone table and add it to the project. The new report is saved within the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_openFieldsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td>
<td>Fields<br/><i>esri_reports_openFieldsButton</i><br/>            View the fields for the report.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_openWatermarksButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OverlayWatermarkPreset32.png"></span></td>
<td>Watermark<br/><i>esri_reports_openWatermarksButton</i><br/>            View the watermarks of the report.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New Report<br/><i>esri_reports_projectContainer_NewReport</i><br/>            Create a new report and add it to the project. The new report is saved within the project.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Open<br/><i>esri_reports_projectItem_OpenReportView</i><br/>            View the report.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_projectItem_RemoveReport"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_reports_projectItem_RemoveReport</i><br/>            Remove the layout from the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_projectItem_ReportProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_reports_projectItem_ReportProperties</i><br/>            View the properties of the report.<i></i></td>
</tr>
<tr>
<td><span title="esri_reports_removeGroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Remove group<br/><i>esri_reports_removeGroupButton</i><br/>            Remove group.<i></i></td>
</tr>
</table>
<h4><a id="mapping">Mapping</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td><span title="esri_domainview_commitButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br/><i>esri_domainview_commitButton</i><br/>            Save the modifications to the workspace.<br/>Condition: <i>esri_mapping_domainsView_hasEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_domainview_createnewdomainButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainNew32.png"></span></td>
<td>New Domain<br/><i>esri_domainview_createnewdomainButton</i><br/>            Create a new domain.<br/>Condition: <i>esri_license_hasStandardLicenseOrDatasourceIsFileGDBCondition</i></td>
</tr>
<tr>
<td><span title="esri_domainview_editCopyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_domainview_editCopyButton</i><br/>            Copy the selected domains to the clipboard.<br/>Condition: <i>esri_mapping_domainsView_selectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_domainview_editCutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_domainview_editCutButton</i><br/>            Cut the selected domains to the clipboard.<br/>Condition: <i>esri_mapping_domainsView_cutCondition</i></td>
</tr>
<tr>
<td><span title="esri_domainview_editDeleteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br/><i>esri_domainview_editDeleteButton</i><br/>            Deletes the selected domain or selected coded value(s).<br/>Condition: <i>esri_mapping_domainsView_deleteCondition</i></td>
</tr>
<tr>
<td><span title="esri_domainview_editPasteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_domainview_editPasteButton</i><br/>            Paste the selected domains from the clipboard.<br/>Condition: <i>esri_mapping_domainsView_copiedCondition</i></td>
</tr>
<tr>
<td><span title="esri_editing_selectAllInLayer"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>Select All In Layer<br/><i>esri_editing_selectAllInLayer</i><br/>Select All in Selected Layer<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_fieldsview_commitButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br/><i>esri_fieldsview_commitButton</i><br/>            Save the modifications to the table.<br/>Condition: <i>esri_mapping_fieldsView_hasEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_fieldsview_createnewfieldButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldNew32.png"></span></td>
<td>New Field<br/><i>esri_fieldsview_createnewfieldButton</i><br/>            Create a new field.<br/>Condition: <i>esri_mapping_fieldsView_canAdd</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_domainsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br/><i>esri_fieldview_domainsButton</i><br/>            Open a view of the domains in the layer or table.<br/>Condition: <i>esri_mapping_fieldsView_canOpenDomains</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_editCopyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_fieldview_editCopyButton</i><br/>            Copy the selected fields to the clipboard.<br/>Condition: <i>esri_mapping_fieldsView_selectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_editCutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_fieldview_editCutButton</i><br/>            Cut the selected fields to the clipboard.<br/>Condition: <i>esri_mapping_fieldsView_cutCondition</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_editDeleteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br/><i>esri_fieldview_editDeleteButton</i><br/>            Delete the selected fields.<br/>Condition: <i>esri_mapping_fieldsView_deleteCondition</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_editPasteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_fieldview_editPasteButton</i><br/>            Paste the selected fields from the clipboard.<br/>Condition: <i>esri_mapping_fieldsView_copiedCondition</i></td>
</tr>
<tr>
<td><span title="esri_fieldview_subtypesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td>
<td>Subtypes<br/><i>esri_fieldview_subtypesButton</i><br/>            Open a view of the subtypes in the layer or table.<br/>Condition: <i>esri_mapping_fieldsView_canOpenSubtypes</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addArchiveTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Add_Archive_Table32.png"></span></td>
<td>Add Archive<br/><i>esri_mapping_addArchiveTableButton</i><br/>            Add archive table for the selected map member.<br/>Condition: <i>esri_mapping_mapMemberSelectedIsArchiveEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addCoreStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add System Style<br/><i>esri_mapping_addCoreStyleButton</i><br/>Add one or more system styles provided with the software to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_addCoverageDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>Add From Coverage<br/><i>esri_mapping_addCoverageDataButton</i><br/>            Add data from a composite file-based dataset to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Add custom...<br/><i>esri_mapping_addCustomRasterProcessingTemplateButton</i><br/>            Add a custom raster processing template.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_addCustomStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add Style<br/><i>esri_mapping_addCustomStyleButton</i><br/>Navigate to an existing style and add it to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_addDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add Data<br/><i>esri_mapping_addDataButton</i><br/>            Add data to the map.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addFileDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>Add From File<br/><i>esri_mapping_addFileDataButton</i><br/>            Add data from a spatial data file to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addFromFileButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DataAdd32.png"></span></td>
<td>From File<br/><i>esri_mapping_addFromFileButton</i><br/>            Add spatial data files to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addGeoDatabaseDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseAdd32.png"></span></td>
<td>Add From Geodatabase<br/><i>esri_mapping_addGeoDatabaseDataButton</i><br/>            Add data from a geodatabase to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addQueryLayerDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQueryLayer32.png"></span></td>
<td>Add From Query Layer<br/><i>esri_mapping_addQueryLayerDataButton</i><br/>            Add data from a SQL query layer to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addSelectedRastersToViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Map<br/><i>esri_mapping_addSelectedRastersToViewButton</i><br/>            Add the selected rasters as a new group layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_addServiceDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>Add From Service<br/><i>esri_mapping_addServiceDataButton</i><br/>            Add data from a GIS service to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_addToFavoritesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericStarGreen16.png"></span></td>
<td>Add to Favorites<br/><i>esri_mapping_addToFavoritesButton</i><br/>Save a copy of the currently selected style class item directly into the Favorites style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_addXYDataButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoToXY32.png"></span></td>
<td>Add From XY Coordinate Data<br/><i>esri_mapping_addXYDataButton</i><br/>            Add data from a file containing x,y coordinates to a map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_adjustableAppendTransitionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimAdjustableTransition32.png"></span></td>
<td>Adjustable<br/><i>esri_mapping_adjustableAppendTransitionButton</i><br/>            This path has configurable smooth turns between keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_animationExportButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimExportMovie32.png"></span></td>
<td>Movie<br/><i>esri_mapping_animationExportButton</i><br/>            Export the animation using preset or custom settings.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_animationLockViewSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapFrame32.png"></span></td>
<td>Lock View Size<br/><i>esri_mapping_animationLockViewSizeButton</i><br/>            Limit the view size to more closely represent the export resolution.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_animationPreviewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimPreviewFrame32.png"></span></td>
<td>Preview<br/><i>esri_mapping_animationPreviewButton</i><br/>            Preview an exported frame for the current time in the animation.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_animationRemoveTrack"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Remove<br/><i>esri_mapping_animationRemoveTrack</i><br/>            Delete all keyframes and close animation.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_animationTimelineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimTrackEdit32.png"></span></td>
<td>Timeline<br/><i>esri_mapping_animationTimelineButton</i><br/>            Show the Animation Timeline pane to edit keyframes along a timeline.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_annotateSelectedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionAnnotateSelected32.png"></span></td>
<td>Annotate Selected<br/><i>esri_mapping_annotateSelectedButton</i><br/>            Create annotation for selected features.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Append<br/><i>esri_mapping_appendTransitionButton</i><br/>            Add a keyframe using the selected transition.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_basemapConvertButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert Basemap<br/><i>esri_mapping_basemapConvertButton</i><br/>            Convert map type between map and basemap.<br/>Condition: <i>esri_mapping_BasemapConvertCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_bringForwardButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_Forward32.png"></span></td>
<td>Bring Forward<br/><i>esri_mapping_bringForwardButton</i><br/>            Increase depth priority by one.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_bringToFrontButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td>
<td>Bring To Front<br/><i>esri_mapping_bringToFrontButton</i><br/>            Set layer to highest depth priority.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_browseThumbnailButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import<br/><i>esri_mapping_browseThumbnailButton</i><br/>Import thumbnail for the selected item.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_changeTimeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td>
<td>Change Moment<br/><i>esri_mapping_changeTimeButton</i><br/>            Change the data source time moment.<br/>Condition: <i>esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_changeVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ChangeVersion32.png"></span></td>
<td>Change Version<br/><i>esri_mapping_changeVersionButton</i><br/>            Change the data source version.<br/>Condition: <i>esri_mapping_dataSourceSelectedIsValidForChangeVersionCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_clearInteractiveAnalysisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Clear All<br/><i>esri_mapping_clearInteractiveAnalysisButton</i><br/>            Remove all exploratory analysis objects from the current scene.<br/>Condition: <i>esri_mapping_ViewingMode3DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_clearLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear Selection<br/><i>esri_mapping_clearLayerSelectionButton</i><br/>            Deselect the selected features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_ClearMapReferenceScale"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Reference Scale<br/><i>esri_mapping_ClearMapReferenceScale</i><br/>            Clear the reference scale for the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_clearSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td>
<td>Clear<br/><i>esri_mapping_clearSelectionButton</i><br/>            Deselect all currently selected features.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_clearSelectionLasPointsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected16.png"></span></td>
<td>Clear<br/><i>esri_mapping_clearSelectionLasPointsButton</i><br/>            Deselect all currently selected LAS points.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_clearTableRecordSelection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ClearSelection16.png"></span></td>
<td>Clear<br/><i>esri_mapping_clearTableRecordSelection</i><br/>            Deselect all the currently selected rows.<br/>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_constraintsOnButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingDynamicConstraintsToggle32.png"></span></td>
<td>Constraints<br/><i>esri_mapping_constraintsOnButton</i><br/>            Turn dynamic constraints on or off for interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Copy Coordinates<br/><i>esri_mapping_copyCoordinates</i><br/>            Copy the current coordinates to the clipboard.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_copyRecordsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionCopySelectedFeatures32.png"></span></td>
<td>Copy Records<br/><i>esri_mapping_copyRecordsButton</i><br/>            Copy selected feature records to clipboard.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_copySelectedLayersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_mapping_copySelectedLayersButton</i><br/>            Copy the selected layers to the clipboard.<br/>Condition: <i>esri_mapping_canCopySelectedLayersCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_copyStyleItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_mapping_copyStyleItemButton</i><br/>Copy the selected style class item(s) to the clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_createBookmark"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkCreateStar32.png"></span></td>
<td>New Bookmark...<br/><i>esri_mapping_createBookmark</i><br/>            Bookmarks are stored with the map or scene that captured them and can be used with any open view.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New Mosaic<br/><i>esri_mapping_createMosaicDatasetButton</i><br/>            Create a new mosaic dataset.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_createNewVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td>
<td>New Version<br/><i>esri_mapping_createNewVersionButton</i><br/>              Create a new version.<br/>Condition: <i>esri_mapping_itemSelectedIsVersionableAndNoEditsAndNotBranchClientServerCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_createSelectionLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CreateFromSelection32.png"></span></td>
<td>Make Layer From Selected Features<br/><i>esri_mapping_createSelectionLayerButton</i><br/>            Make a copy of this layer using just the currently selected features.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_createSelectionLayerButton_Ribbon"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CreateFromSelection32.png"></span></td>
<td>Layer From Selection<br/><i>esri_mapping_createSelectionLayerButton_Ribbon</i><br/>            Make a copy of this layer using just the currently selected features.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_createThumbnail"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create Thumbnail<br/><i>esri_mapping_createThumbnail</i><br/>            Generate thumbnail for the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_createThumbnailButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ItemThumbnailCreate32.png"></span></td>
<td>Create<br/><i>esri_mapping_createThumbnailButton</i><br/>Create thumbnail on the selected item.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Custom<br/><i>esri_mapping_customBandCombinationButton</i><br/>            Choose the band combination to use to display your multiple band raster layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_cutStyleItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_mapping_cutStyleItemButton</i><br/>Cut the selected style class item(s) to the clipboard.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_deleteInteractiveAnalysisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Delete<br/><i>esri_mapping_deleteInteractiveAnalysisButton</i><br/>            Delete this item.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_deleteStyleItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_mapping_deleteStyleItemButton</i><br/>Delete the selected style class item(s).<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_depthPriorityButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Bring_To_Front32.png"></span></td>
<td>Depth Priority<br/><i>esri_mapping_depthPriorityButton</i><br/>            Open depth priority dialog.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_designPopupsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PopupPane32.png"></span></td>
<td>Configure Pop-ups<br/><i>esri_mapping_designPopupsButton</i><br/>            Show the Pop-ups pane to configure the content of the selected layer.<br/>Condition: <i>esri_mapping_singleMapMemberSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Disable Pop-ups<br/><i>esri_mapping_disablePopupsButton</i><br/>            Remove the pop-up configuration for this layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_edgeSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEdge32.png"></span></td>
<td>Edge Snapping<br/><i>esri_mapping_edgeSnappingButton</i><br/>            Snap to lines or polygons when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_elementSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingElement16.png"></span></td>
<td>Element Snapping<br/><i>esri_mapping_elementSnappingButton</i><br/>            Snap to other elements when using interactive layout tools.<br/>Condition: <i>esri_mapping_layoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_enableAnimationButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimBuild32.png"></span></td>
<td>Add<br/><i>esri_mapping_enableAnimationButton</i><br/>            Add an animation for the current map.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_enablePopupsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool16.png"></span></td>
<td>Enable Pop-ups<br/><i>esri_mapping_enablePopupsButton</i><br/>            Enable the configuration of pop-up content for this layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_endSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingEnd32.png"></span></td>
<td>End Snapping<br/><i>esri_mapping_endSnappingButton</i><br/>            Snap to the start or end points of lines when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_exploreContext"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3DNavigationTool32.png"></span></td>
<td>Explore<br/><i>esri_mapping_exploreContext</i><br/>1. View pop-ups and pan2. Zoom, rotate / tilt (3D-only)3. Zoom continuousQuick shortcuts:Shift = zoom rectangleShift + click = center and zoomN = point northB = look around (in 3D)C = explore when using another toolV = rotate / tilt<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_extrudedPathFeedbackButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackExtruded32.png"></span></td>
<td>Extruded Path and Keyframes<br/><i>esri_mapping_extrudedPathFeedbackButton</i><br/>            Display the animation extruded path and keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_filterByVariablesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterIScientificVariables32.png"></span></td>
<td>Variables<br/><i>esri_mapping_filterByVariablesButton</i><br/>Filter by variables.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_fixedAppendTransitionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFixedTransition32.png"></span></td>
<td>Fixed<br/><i>esri_mapping_fixedAppendTransitionButton</i><br/>            This path has smooth turns between keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_fixedZoomInButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Fixed Zoom In<br/><i>esri_mapping_fixedZoomInButton</i><br/>            Zoom in a fixed distance.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_fixedZoomOutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Fixed Zoom Out<br/><i>esri_mapping_fixedZoomOutButton</i><br/>            Zoom out a fixed distance.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_flashSelectedKMLPlacemarks"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/KMLFlashPlacemark32.png"></span></td>
<td>Flash placemark<br/><i>esri_mapping_flashSelectedKMLPlacemarks</i><br/>            Flashes the selected KML placemarks in the TOC.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_GISServerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ServerGenericAdd32.png"></span></td>
<td>GIS Server<br/><i>esri_mapping_GISServerButton</i><br/>            Add a GIS Server connection to the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_globe3DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td>
<td>Global<br/><i>esri_mapping_globe3DViewButton</i><br/>            Change map to 3D global view.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_gotoXY"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GoToXY16.png"></span></td>
<td>Go To XY<br/><i>esri_mapping_gotoXY</i><br/>            Navigate to specified x,y coordinates.<br/>Condition: <i>esri_mapping_disabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_gridOnButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/editingbackgroundgridtoggle32.png"></span></td>
<td>Grid<br/><i>esri_mapping_gridOnButton</i><br/>            Turn reference grid on or off for interactive tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_groupSelectedLayersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroup16.png"></span></td>
<td>Group<br/><i>esri_mapping_groupSelectedLayersButton</i><br/>            Create a new group layer containing the selected layers.<br/>Condition: <i>esri_mapping_CanGroupSelectedLayersCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_guideSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingGuide16.png"></span></td>
<td>Guide Snapping<br/><i>esri_mapping_guideSnappingButton</i><br/>            Snap to guides when using interactive layout tools.<br/>Condition: <i>esri_mapping_layoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Hide Selection<br/><i>esri_mapping_hideSelectedFeaturesButton</i><br/>            Hide seleced features.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_historicalViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnectionTime32.png"></span></td>
<td>Historical Moments<br/><i>esri_mapping_historicalViewButton</i><br/>            View the datasource at different points in time.<br/>Condition: <i>esri_mapping_dataSourceSelectedIsValidForChangeMomentCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_hopAppendTransitionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimHopTransition32.png"></span></td>
<td>Hop<br/><i>esri_mapping_hopAppendTransitionButton</i><br/>            This path has configurable bounces between keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_importFileStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport16.png"></span></td>
<td>Import<br/><i>esri_mapping_importFileStyleButton</i><br/>Import an existing .style file(s) to create a .stylx file(s) and add it to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_importFileStylxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add Style<br/><i>esri_mapping_importFileStylxButton</i><br/>Add the selected style(s) to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_importMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapDocumentImport32.png"></span></td>
<td>Import Map<br/><i>esri_mapping_importMapButton</i><br/>            Import an existing ArcMap, ArcGlobe, or ArcScene document, a map or basemap package, or a map or layout file to the project.The original data frames and layout are converted to the ArcGIS Pro format, if appropriate, and added to the project. Future changes to the original document are not reflected in the project. One of the new maps or layouts is opened in a view.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_importMapLocalButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td>
<td>Import<br/><i>esri_mapping_importMapLocalButton</i><br/>            Import an existing ArcMap, ArcGlobe, or ArcScene document, a map or basemap package, or a map file to the project.The original data frames and layout are converted to the ArcGIS Pro format, if appropriate, and added to the project. Future changes to the original document are not reflected in the project. One of the new maps or the layout is opened in a view.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_importPortalStylxButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylexFileAdd16.png"></span></td>
<td>Add Style<br/><i>esri_mapping_importPortalStylxButton</i><br/>Add the selected style(s) to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_importStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileImport16.png"></span></td>
<td>Import<br/><i>esri_mapping_importStyleButton</i><br/>Import an existing .style file(s) to create a .stylx file(s) and add it to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_importThumbnail"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport32.png"></span></td>
<td>Import Thumbnail<br/><i>esri_mapping_importThumbnail</i><br/>            Import thumbnail for the map.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Visible Layers<br/><i>esri_mapping_infoAllLayersButton</i><br/>            View pop-up information for features from all visible layers.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_infographicSettingsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ConfigureInfographics32.png"></span></td>
<td>Configure Infographics<br/><i>esri_mapping_infographicSettingsButton</i><br/>            Choose from popular data collections and categorized variables to display when using the Infographics tool.<br/>Condition: <i>esri_mapping_infographic_signedIn_condition</i></td>
</tr>
<tr>
<td></td> 
<td>Selectable Layers<br/><i>esri_mapping_infoSelectableLayersButton</i><br/>            View pop-up information for features from all selectable layers.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Selected in Contents<br/><i>esri_mapping_infoSelectedTOCButton</i><br/>            View pop-up information for features from the layer selected in the Contents pane.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Topmost Layer<br/><i>esri_mapping_infoTopmostLayerButton</i><br/>            View pop-up information for features only from the topmost layer.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_intersectionSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingIntersection32.png"></span></td>
<td>Intersection Snapping<br/><i>esri_mapping_intersectionSnappingButton</i><br/>            Snap to the intersection of two or more line or polygons features when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_keyFeedbackButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKey32.png"></span></td>
<td>Keyframes<br/><i>esri_mapping_keyFeedbackButton</i><br/>            Display the animation keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_keyPathFeedbackButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackKeyPath32.png"></span></td>
<td>Path and Keyframes<br/><i>esri_mapping_keyPathFeedbackButton</i><br/>            Display the animation path and keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelAbbreviationDictionariesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingAbbreviationDictionary16.png"></span></td>
<td>Abbreviation Dictionaries...<br/><i>esri_mapping_labelAbbreviationDictionariesButton</i><br/>            Create and edit abbreviation dictionaries. Abbreviation dictionaries are used to shorten long labels to fit within small spaces.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassClearScalesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Limits<br/><i>esri_mapping_labelClassClearScalesButton</i><br/>            Draw the label class at all zoom levels.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassCopyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy32.png"></span></td>
<td>Copy<br/><i>esri_mapping_labelClassCopyButton</i><br/>            Copy the settings of the selected label class<br/>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Create Label Class...<br/><i>esri_mapping_labelClassCreateButton</i><br/>            Create a new label class for the chosen layer.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Create...<br/><i>esri_mapping_labelClassCreateSelectedButton</i><br/>            Create a new label class for the chosen layer.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassExpressionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingTabExpression16.png"></span></td>
<td>Expression<br/><i>esri_mapping_labelClassExpressionButton</i><br/>            Set the label expression for the current label class.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteExpressionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Expression<br/><i>esri_mapping_labelClassPasteExpressionButton</i><br/>            Paste the expression of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteLabelClassButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>All Properties<br/><i>esri_mapping_labelClassPasteLabelClassButton</i><br/>            Paste the settings of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteLabelingPropsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Placement Properties<br/><i>esri_mapping_labelClassPasteLabelingPropsButton</i><br/>            Paste the labeling properties of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteSQLQueryButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>SQL Query<br/><i>esri_mapping_labelClassPasteSQLQueryButton</i><br/>            Paste the SQL query of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteTextSymbolButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Text Symbol Properties<br/><i>esri_mapping_labelClassPasteTextSymbolButton</i><br/>            Paste the text symbol properties of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPasteVisibilityRangeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Visibility Range<br/><i>esri_mapping_labelClassPasteVisibilityRangeButton</i><br/>            Paste the visibility range of the label class<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingManager32.png"></span></td>
<td>Labeling Properties...<br/><i>esri_mapping_labelClassPropertiesButton</i><br/>            Show labeling properties for selected label class.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassRemoveAllButThisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td>
<td>Remove All But This<br/><i>esri_mapping_labelClassRemoveAllButThisButton</i><br/>            Remove all label classes on the layer except for this label class.<br/>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Remove Label Class<br/><i>esri_mapping_labelClassRemoveButton</i><br/>            Remove the label class shown in the Label Class drop-down menu.<br/>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassRemoveSelectedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td>
<td>Remove<br/><i>esri_mapping_labelClassRemoveSelectedButton</i><br/>            Remove the selected label classes from the layer.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Rename Label Class...<br/><i>esri_mapping_labelClassRenameButton</i><br/>            Rename the label class shown in the Label Class drop-down menu.<br/>Condition: <i>esri_mapping_singleLabelClassSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelClassSQLQueryButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SQLQuery16.png"></span></td>
<td>SQL Query<br/><i>esri_mapping_labelClassSQLQueryButton</i><br/>            Set the SQL Query for the current label class.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelConvertLabelsToAnnoMenuButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td>
<td>Convert Labels To Annotation...<br/><i>esri_mapping_labelConvertLabelsToAnnoMenuButton</i><br/>            Convert labels to annotation. Annotation allows individual text graphics to be edited and stored in the geodatabase.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelConvertLabelsToAnnoRibbonButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td>
<td>Convert To Annotation<br/><i>esri_mapping_labelConvertLabelsToAnnoRibbonButton</i><br/>            Convert labels to annotation. Annotation allows individual text graphics to be edited and stored in the geodatabase.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Use Maplex Label Engine<br/><i>esri_mapping_labelEngineButton</i><br/>            Switch between the Maplex Label Engine and the Standard Label Engine for the current map.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Draft Quality<br/><i>esri_mapping_labelEngineQualityButton</i><br/>            Achieve better performance at the expense of labeling quality. This option is useful when initially setting up the labeling properties.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelFeatureLayerEnableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td>
<td>Label<br/><i>esri_mapping_labelFeatureLayerEnableButton</i><br/>            Enable labeling of the layer.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelKeyNumberingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingKeyNumbering16.png"></span></td>
<td>Key Numbering...<br/><i>esri_mapping_labelKeyNumberingButton</i><br/>            Create and edit key numbering groups. Key numbering groups are used when labeling crowded areas. A table is provided showing the key numbers and the original labels.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelKMLLayerEnableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td>
<td>Label<br/><i>esri_mapping_labelKMLLayerEnableButton</i><br/>            Enable labeling of the placemarks in the KML layer.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelPauseButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPause16.png"></span></td>
<td>Pause<br/><i>esri_mapping_labelPauseButton</i><br/>            Suspend labeling in the current map. You can continue to work, but the labels are not redrawn.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelPriorityRankingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingPriorityRanking16.png"></span></td>
<td>Priorities...<br/><i>esri_mapping_labelPriorityRankingButton</i><br/>            Display and set labeling priorities for the current map. Labels with a higher priority will generally be placed first.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelSceneLayerEnableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingOnOff32.png"></span></td>
<td>Label<br/><i>esri_mapping_labelSceneLayerEnableButton</i><br/>            Enable labeling of the on the layer.<br/>Condition: <i>esri_mapping_labeledSceneLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelTextSymbolDecreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolDecreaseSize16.png"></span></td>
<td>Shrink Font<br/><i>esri_mapping_labelTextSymbolDecreaseSizeButton</i><br/>            Make the labels smaller.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelTextSymbolIncreaseSizeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TextSymbolIncreaseSize16.png"></span></td>
<td>Grow Font<br/><i>esri_mapping_labelTextSymbolIncreaseSizeButton</i><br/>            Make the labels larger.<br/>Condition: <i>esri_mapping_labeledLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelToAnnotationButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingConvertToAnnotation32.png"></span></td>
<td>Labels to Annotation<br/><i>esri_mapping_labelToAnnotationButton</i><br/>            Convert labels to annotation.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelViewUnplacedButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingViewUnplaced16.png"></span></td>
<td>View Unplaced<br/><i>esri_mapping_labelViewUnplacedButton</i><br/>            Draw the labels that could not be placed.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_labelWeightRankingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingWeightRanking16.png"></span></td>
<td>Weights...<br/><i>esri_mapping_labelWeightRankingButton</i><br/>            Display and set labeling weights for the current map. Label weights control how strongly features will act as barriers to label placement.<br/>Condition: <i>esri_mapping_mapViewingMode2DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerClearScalesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerScaleClear32.png"></span></td>
<td>Clear Limits<br/><i>esri_mapping_layerClearScalesButton</i><br/>            Draw the layer at all zoom levels.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerDisplayFilters"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Filter32.png"></span></td>
<td>Display Filters<br/><i>esri_mapping_layerDisplayFilters</i><br/>            Show the display filters pane.<br/>Condition: <i>esri_mapping_FeatureLayerIn2DMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_layerFlickerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EffectsFlicker16.png"></span></td>
<td>Flicker Button<br/><i>esri_mapping_layerFlickerButton</i><br/>            Display the layers underneath a particular layer by quickly turning it on and off. This is useful for temporal change detection (especially of satellite images or aerial photographs taken at different times of the same location), data quality comparison, and other analysis where you want to see the difference between layers.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_linearAppendTransitionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimLinearTransition32.png"></span></td>
<td>Linear<br/><i>esri_mapping_linearAppendTransitionButton</i><br/>            This path has straight lines between keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_lineOfSightPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td>
<td>Line of Sight Properties<br/><i>esri_mapping_lineOfSightPropertiesButton</i><br/>            Open the properties for this line of sight.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_localFeatureCacheClearCache"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Clear Feature Cache<br/><i>esri_mapping_localFeatureCacheClearCache</i><br/>            Clear feature cache.<br/>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_localFeatureCacheFillCache"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>Cache Features<br/><i>esri_mapping_localFeatureCacheFillCache</i><br/>            Cache Features.<br/>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Candidate Pop-up<br/><i>esri_mapping_locateCandidatePopup</i><br/>            View detailed information by clicking the locator candidate in the map or scene view.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_locateReverseGeocode"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td>
<td>What's here?<br/><i>esri_mapping_locateReverseGeocode</i><br/>            Click on a feature or location on the map or scene to see address and coordinate information.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_lockToSelectedRastersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLockYellow32.png"></span></td>
<td>Lock To Selection<br/><i>esri_mapping_lockToSelectedRastersButton</i><br/>            Display only the selected rasters.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_makeOnlySelectableLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySelectableLayer32.png"></span></td>
<td>Make this the only selectable layer<br/><i>esri_mapping_makeOnlySelectableLayerButton</i><br/>            Make the selected layer the only selectable layer in the map.<br/>Condition: <i>esri_mapping_singleBasicFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_makeOnlySnappableLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OnlySnappableLayer32.png"></span></td>
<td>Make this the only snappable layer<br/><i>esri_mapping_makeOnlySnappableLayerButton</i><br/>            Make the selected layer the only snappable layer in the map.<br/>Condition: <i>esri_mapping_singleFeatureLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_ManageStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/CogWheel16.png"></span></td>
<td>Manage<br/><i>esri_mapping_ManageStyleButton</i><br/>Open the style to view or modify its style items.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_map2DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td>
<td>Map<br/><i>esri_mapping_map2DViewButton</i><br/>            View map in 2D.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenu_ExportMap"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericExport32.png"></span></td>
<td>Export To File...<br/><i>esri_mapping_mapContextMenu_ExportMap</i><br/>            Export the map to a file on disk.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuContainmentViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContainmentMap32.png"></span></td>
<td>Open<br/><i>esri_mapping_mapContextMenuContainmentViewButton</i><br/>            View a containment map.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Convert To Map<br/><i>esri_mapping_mapContextMenuConvertStereoMapTo2DMapButton</i><br/>Convert a stereo map to a 2D map.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Convert To Scene<br/><i>esri_mapping_mapContextMenuConvertStereoMapTo3DSceneButton</i><br/>Convert a stereo map to a 3D scene.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertTo2DButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert To Map<br/><i>esri_mapping_mapContextMenuConvertTo2DButton</i><br/>            Convert a 3D map to a 2D map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertTo3DButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert To Scene<br/><i>esri_mapping_mapContextMenuConvertTo3DButton</i><br/>            Convert a 2D map to a 3D map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertToBasemapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td>
<td>Convert To Basemap<br/><i>esri_mapping_mapContextMenuConvertToBasemapButton</i><br/>            Convert a map to a basemap.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuConvertToMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapMap32.png"></span></td>
<td>Convert To Map<br/><i>esri_mapping_mapContextMenuConvertToMapButton</i><br/>            Convert a basemap to a map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuGlobe3DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobe32.png"></span></td>
<td>Open Global View<br/><i>esri_mapping_mapContextMenuGlobe3DViewButton</i><br/>            View a map in a 3D global view.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuMap2DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Map32.png"></span></td>
<td>Open<br/><i>esri_mapping_mapContextMenuMap2DViewButton</i><br/>            View a map in 2D.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuNetworkDiagramViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DiagramMap32.png"></span></td>
<td>Open<br/><i>esri_mapping_mapContextMenuNetworkDiagramViewButton</i><br/>            View a network diagram.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_mapping_mapContextMenuRemoveButton</i><br/>            Delete a project item.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapContextMenuScene3DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td>
<td>Open Local View<br/><i>esri_mapping_mapContextMenuScene3DViewButton</i><br/>            View a map in a 3D local view.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Open<br/><i>esri_mapping_mapContextMenuStereoMapViewButton</i><br/>            View stereo map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapConvertButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/3D2DDisplay32.png"></span></td>
<td>Convert<br/><i>esri_mapping_mapConvertButton</i><br/>            Convert map between 2D and 3D.<br/>Condition: <i>esri_mapping_MapConvertCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_mapPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_mapping_mapPropertiesButton</i><br/>            Show properties for the map.<br/>Condition: <i>esri_mapping_mapSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_midpointSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingMidpoint32.png"></span></td>
<td>Midpoint Snapping<br/><i>esri_mapping_midpointSnappingButton</i><br/>            Snap to the midpoint of line or polygon segments when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_moveCameraToInteractiveAnalysisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomIn32.png"></span></td>
<td>Zoom To<br/><i>esri_mapping_moveCameraToInteractiveAnalysisButton</i><br/>            Move the camera to this view point.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_moveToInteractiveAnalysisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingMoveTool32.png"></span></td>
<td>Move to...<br/><i>esri_mapping_moveToInteractiveAnalysisButton</i><br/>            Specify coordinates to move to.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_moveToKMLNode"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail32.png"></span></td>
<td>Go to camera position<br/><i>esri_mapping_moveToKMLNode</i><br/>            Reposition the point of view to the node’s snapshot.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_navigationControl"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NavControl32.png"></span></td>
<td>Navigator<br/><i>esri_mapping_navigationControl</i><br/>            Show or hide the navigator control.<br/>Condition: <i>esri_mapping_pane_core</i></td>
</tr>
<tr>
<td><span title="esri_mapping_navigationOptionsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td>
<td>Navigation Options<br/><i>esri_mapping_navigationOptionsButton</i><br/>            Set navigation options.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_new2DGroupLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br/><i>esri_mapping_new2DGroupLayerButton</i><br/>            Create a new group layer in the 2D Layers category.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_new3DGroupLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br/><i>esri_mapping_new3DGroupLayerButton</i><br/>            Create a new group layer in the 3D Layers category.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newBasemapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BasemapNew32.png"></span></td>
<td>New Basemap<br/><i>esri_mapping_newBasemapButton</i><br/>            Create a new basemap. The new basemap is saved within the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_newColor"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorSelector32.png"></span></td>
<td>Color<br/><i>esri_mapping_newColor</i><br/>Add a new color to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newColorScheme"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ColorRamp32.png"></span></td>
<td>Color Scheme<br/><i>esri_mapping_newColorScheme</i><br/>Add a new color scheme to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newGroupLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerGroupNew16.png"></span></td>
<td>New Group Layer<br/><i>esri_mapping_newGroupLayerButton</i><br/>            Create a new group layer in the map.<br/>Condition: <i>esri_mapping_CanAddGroupLayerCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_newLineSymbol"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementCurve32.png"></span></td>
<td>Line Symbol<br/><i>esri_mapping_newLineSymbol</i><br/>Add a new line symbol to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td>
<td>New Map<br/><i>esri_mapping_newMapButton</i><br/>            Create a new map for displaying data in two dimensions. The new map is saved within the project.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_newMaplexLabelPlacement"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td>
<td>Maplex Label Placement<br/><i>esri_mapping_newMaplexLabelPlacement</i><br/>Add a new Maplex label placement to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newMeshSymbol"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/NewMeshSymbol32.png"></span></td>
<td>Mesh Symbol<br/><i>esri_mapping_newMeshSymbol</i><br/>Add a new mesh symbol to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newMobileStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MobileStyleNew16.png"></span></td>
<td>New Mobile Style<br/><i>esri_mapping_newMobileStyleButton</i><br/>Create a new, empty mobile style and add it to the project.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newPointSymbol"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementMarker32.png"></span></td>
<td>Point Symbol<br/><i>esri_mapping_newPointSymbol</i><br/>Add a new point symbol to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newPolygonSymbol"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementPolygon32.png"></span></td>
<td>Polygon Symbol<br/><i>esri_mapping_newPolygonSymbol</i><br/>Add a new polygon symbol to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newSceneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGlobalSceneNew32.png"></span></td>
<td>New Scene<br/><i>esri_mapping_newSceneButton</i><br/>            Create a new scene for displaying three dimensional data. A new global scene is saved within the project.Global scenes can be converted to local scenes to view the data with a local perspective.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_newStandardLabelPlacement"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LabelingProperties32.png"></span></td>
<td>Standard Label Placement<br/><i>esri_mapping_newStandardLabelPlacement</i><br/>Add a new label placement to the current style.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New Stereo Map<br/><i>esri_mapping_newStereoMapButton</i><br/>Create a new stereo map for stereo vision using an image pair taken from two different vantage points. The new stereo map is saved within the project.<br/>Condition: <i>esri_mapping_openProjectAndHasIAELicCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_newStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/StylxFileNew16.png"></span></td>
<td>New Style<br/><i>esri_mapping_newStyleButton</i><br/>Create a new, empty style and add it to the project.<i></i></td>
</tr>
<tr>
<td></td> 
<td>New<br/><i>esri_mapping_newStyleItemInCurrentClass</i><br/>Add a new style item of the current style class into the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_newTextSymbol"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ElementText32.png"></span></td>
<td>Text Symbol<br/><i>esri_mapping_newTextSymbol</i><br/>Add new text symbol to the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_nextExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueRightArrowLongTail16.png"></span></td>
<td>Next Extent<br/><i>esri_mapping_nextExtentButton</i><br/>            Go to the next extent.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Download Map<br/><i>esri_mapping_offlineDownloadButton</i><br/>            Take a map offline.<br/>Condition: <i>esri_mapping_mapHasAtLeastOneSyncEnabledLayerCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Remove<br/><i>esri_mapping_offlineRemoveButton</i><br/>            Remove offline map.<br/>Condition: <i>esri_mapping_mapHasAtLeastOneSyncableLayerCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Sync<br/><i>esri_mapping_offlineSyncButton</i><br/>            Synchronize offline map.<br/>Condition: <i>esri_mapping_mapHasAtLeastOneSyncableLayerCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Build Definition Query<br/><i>esri_mapping_openDefQueryButton</i><br/>            Enter a definition query expression to display only a subset of features in the layer or table.<br/>Condition: <i>esri_mapping_queryDefSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Range<br/><i>esri_mapping_openRangeDefinitionPageButton</i><br/>Open the range definition properties page.<br/>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_openRasterMosaicRulePageButton</i><br/>            Open the mosaicking properties page.<br/>Condition: <i>esri_mapping_dynamicImageServiceLayerWithTableSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_openRasterProcessingTemplatesPageButton</i><br/>            Open the processing templates properties page.<br/>Condition: <i>esri_mapping_imageServiceAndMosaicLayerSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Selection Options<br/><i>esri_mapping_openSelectionOptionsButton</i><br/>            Set selection options.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_openWebMapFromFileButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapNew32.png"></span></td>
<td>Add Web Map<br/><i>esri_mapping_openWebMapFromFileButton</i><br/>            Opens a new map from a .WebMap file. For internal testing only.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_panToCandidateLocation"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td>
<td>Pan To<br/><i>esri_mapping_panToCandidateLocation</i><br/>            Pan the map to center on the selected candidate.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_panToLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td>
<td>Pan To Selection<br/><i>esri_mapping_panToLayerSelectionButton</i><br/>            Pan to the selected features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_panToSelectedKMLFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_32.png"></span></td>
<td>Pan to node<br/><i>esri_mapping_panToSelectedKMLFeatures</i><br/> Pans to the selected KML nodes in the TOC. <i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_panToSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionPanToSelected32.png"></span></td>
<td>Pan To Selection<br/><i>esri_mapping_panToSelectionButton</i><br/>            Pan to the selected features of all layers.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_pasteLayersIntoGroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_mapping_pasteLayersIntoGroupButton</i><br/>            Paste the copied layers into a group layer.<br/>Condition: <i>esri_mapping_pasteLayersIntoGroupCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_pasteLayersIntoMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_mapping_pasteLayersIntoMapButton</i><br/>            Paste the copied layers into the map.<br/>Condition: <i>esri_mapping_pasteLayersIntoMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_pasteStyleItemButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_mapping_pasteStyleItemButton</i><br/>Paste style class items from the clipboard into the current style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_pathFeedbackButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimFeedbackPath32.png"></span></td>
<td>Path<br/><i>esri_mapping_pathFeedbackButton</i><br/>            Display the animation path.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Label Placement Properties<br/><i>esri_mapping_placementPropertiesButton</i><br/>            Customize the placement of your labels using advanced options.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_pointSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingPoint32.png"></span></td>
<td>Point Snapping<br/><i>esri_mapping_pointSnappingButton</i><br/>            Snap to point features when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_prevExtentButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericBlueLeftArrowLongTail16.png"></span></td>
<td>Previous Extent<br/><i>esri_mapping_prevExtentButton</i><br/>            Go to the previous extent.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_projectSettingsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions16.png"></span></td>
<td>Settings<br/><i>esri_mapping_projectSettingsButton</i><br/>            GIS Project Settings.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Background<br/><i>esri_mapping_rasterBackground</i><br/>            Set a pixel value to display as background.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterClearLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear<br/><i>esri_mapping_rasterClearLayerSelectionButton</i><br/>            Deselect the selected features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterLayerSymbologyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br/><i>esri_mapping_rasterLayerSymbologyButton</i><br/>            Show symbology for the selected layer.<br/>Condition: <i>esri_mapping_allRasterLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterMnuViewOneToOne"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageAnalysisZoomOnetoOne32.png"></span></td>
<td>Zoom To Source Resolution<br/><i>esri_mapping_rasterMnuViewOneToOne</i><br/>            Display the selected image at its optimal resolution within the display.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterSelectAllLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>All<br/><i>esri_mapping_rasterSelectAllLayerSelectionButton</i><br/>            Select all features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterViewNorthUp"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageNorthUp32.png"></span></td>
<td>North Up<br/><i>esri_mapping_rasterViewNorthUp</i><br/>            Rotate the map so the top of the display is always oriented toward north.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_rasterViewTopUp"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/RasterImageTopUp32.png"></span></td>
<td>Top Up<br/><i>esri_mapping_rasterViewTopUp</i><br/>            Rotate the map so the top of the display is always oriented to the direction of the sensor when it acquired the image.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_refreshKMLLayerButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/KMLFileRefresh32.png"></span></td>
<td>Refresh<br/><i>esri_mapping_refreshKMLLayerButton</i><br/>Refreshes the selected KML layer in the TOC.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_removeBandCombinationButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_mapping_removeBandCombinationButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_removeSelectedLayersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerTreeDelete32.png"></span></td>
<td>Remove<br/><i>esri_mapping_removeSelectedLayersButton</i><br/>            Remove the selected layers from the map.<br/>Condition: <i>esri_mapping_canRemoveSelectedLayersCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_removeSelectedStandaloneTablesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Remove<br/><i>esri_mapping_removeSelectedStandaloneTablesButton</i><br/>            Remove from the map the selected standalone table.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_removeSelectedStandaloneVideosButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Remove<br/><i>esri_mapping_removeSelectedStandaloneVideosButton</i><br/>            Remove the selected video from the map.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_reselectPrimaryButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ReselectPrimaryRasters32.png"></span></td>
<td>Deselect overviews<br/><i>esri_mapping_reselectPrimaryButton</i><br/>            Remove overviews from selection.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_rotateToInteractiveAnalysisButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingRotateTool32.png"></span></td>
<td>Rotate to...<br/><i>esri_mapping_rotateToInteractiveAnalysisButton</i><br/>            Specify angles to rotate to.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_saveToStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_16.png"></span></td>
<td>Save to Style<br/><i>esri_mapping_saveToStyleButton</i><br/>Save a copy of the currently selected style class item to any editable project style.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_scene3DViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcScene32.png"></span></td>
<td>Local<br/><i>esri_mapping_scene3DViewButton</i><br/>            Change map to 3D local view.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectAllLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>Select All<br/><i>esri_mapping_selectAllLayerSelectionButton</i><br/>            Select all features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectAllSceneLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectAll32.png"></span></td>
<td>Select All<br/><i>esri_mapping_selectAllSceneLayerSelectionButton</i><br/>            Select all features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedSceneLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectAllTableRecordsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSelectAll16.png"></span></td>
<td>All<br/><i>esri_mapping_selectAllTableRecordsButton</i><br/>            Select all rows.<br/>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectContext"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td>
<td>Select Features<br/><i>esri_mapping_selectContext</i><br/>            Select features by clicking them or drawing a box around them.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerDomainsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br/><i>esri_mapping_selectedLayerDomainsViewButton</i><br/>            Open a view of the domains in the layer.<br/>Condition: <i>esri_mapping_selectionSupportsDesignViewDomains</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerFieldsViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td>
<td>Fields<br/><i>esri_mapping_selectedLayerFieldsViewButton</i><br/>            Open a view of the fields in the layer.<br/>Condition: <i>esri_mapping_selectionSupportsDesignView</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td>
<td>Properties<br/><i>esri_mapping_selectedLayerPropertiesButton</i><br/>            Show the properties for the selected layers.<br/>Condition: <i>esri_mapping_layerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerSubtypesViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypesView32.png"></span></td>
<td>Subtypes<br/><i>esri_mapping_selectedLayerSubtypesViewButton</i><br/>            Open a view of the subtypes in the layer.<br/>Condition: <i>esri_mapping_selectionSupportsDesignViewSubtypes</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedLayerSymbologyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br/><i>esri_mapping_selectedLayerSymbologyButton</i><br/>            Show symbology for the selected layer.<br/>Condition: <i>esri_mapping_LayersWithSymbologySelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectedTablePropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>Properties<br/><i>esri_mapping_selectedTablePropertiesButton</i><br/>            Show the properties for the selected table.<br/>Condition: <i>esri_mapping_standaloneTableSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectLasPointsContext"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSelectTool32.png"></span></td>
<td>Select Features<br/><i>esri_mapping_selectLasPointsContext</i><br/>            Select LAS points by clicking them or drawing a box around them.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_selectVisibleRastersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectVisibleRasters32.png"></span></td>
<td>Visible<br/><i>esri_mapping_selectVisibleRastersButton</i><br/>            Select all features within the current view extent and scale.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_sendBackwardButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_Backward32.png"></span></td>
<td>Send Backward<br/><i>esri_mapping_sendBackwardButton</i><br/>            Decrease depth priority by one. Zero is the lowest possible depth priority.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_sendToBackButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Layer_Send_To_Back32.png"></span></td>
<td>Send To Back<br/><i>esri_mapping_sendToBackButton</i><br/>            Set layers depth priority to zero.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_SetMapReferenceScale"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/MapReferenceScale32.png"></span></td>
<td>Set Reference Scale<br/><i>esri_mapping_SetMapReferenceScale</i><br/>            Set a reference scale for the map to draw symbols and text at the desired size when the map is at the specified reference scale.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Show Descriptions<br/><i>esri_mapping_showBookmarkDescription</i><br/>            Toggles the display of bookmark descriptions.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_showBookmarksWindow"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/BookmarkDockWindow32.png"></span></td>
<td>Manage Bookmarks<br/><i>esri_mapping_showBookmarksWindow</i><br/>            Manage bookmarks from a dockable window. You can update, zoom to, remove and rename bookmarks. The bookmark list can be displayed with an optional thumbnail.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Data Source<br/><i>esri_mapping_showDataSourceTOC</i><br/>Show layers in the table of contents by data source.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Drawing Order<br/><i>esri_mapping_showDrawingOrderTOC</i><br/>Show layers in the table of contents by drawing order.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Show Hidden<br/><i>esri_mapping_showHiddenFeaturesButton</i><br/>            Show hidden features.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Perspective Imagery<br/><i>esri_mapping_showImageSpaceItemsTOC</i><br/>Show layers in table of contents prioritized based on the ability to display them in image space.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_showKMLPopup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HTMLPopUpTool32.png"></span></td>
<td>Show Pop-up<br/><i>esri_mapping_showKMLPopup</i><br/> View pop-up information for this KML node. <i></i></td>
</tr>
<tr>
<td></td> 
<td>Labeling<br/><i>esri_mapping_showLabelingTOC</i><br/>Show layers in the table of contents by label class.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_showLayerSymbologyDockPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericLayerSymbology32.png"></span></td>
<td>Symbology<br/><i>esri_mapping_showLayerSymbologyDockPane</i><br/>            Show the Symbology pane to symbolize the layer.<br/>Condition: <i>esri_mapping_EnableDrawingCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_showLocateDockPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Find32.png"></span></td>
<td>Locate<br/><i>esri_mapping_showLocateDockPane</i><br/>            Find locations by typing in an address, place name or coordinate values.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Ortho Mapping<br/><i>esri_mapping_showOrthoMappingTOC</i><br/>Show layers in the table of contents by...<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_showProjectDockPane"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ArcGISProjectWindow32.png"></span></td>
<td>Project<br/><i>esri_mapping_showProjectDockPane</i><br/>            Show the Project pane.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Selection<br/><i>esri_mapping_showSelectionTOC</i><br/>Show layers in the table of contents by whether they're selectable.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Snapping<br/><i>esri_mapping_showSnappingTOC</i><br/>Show layers in the table of contents by whether they're snappable.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Video Metadata<br/><i>esri_mapping_showStandaloneVideoMetadataPaneButton</i><br/>            Show the video metadata pane.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_singleSelectedLayerPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerProperties32.png"></span></td>
<td>Properties<br/><i>esri_mapping_singleSelectedLayerPropertiesButton</i><br/>            Show the properties for the selected layers.<br/>Condition: <i>esri_mapping_singleLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_snappingOnButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ContentsWindowListBySnapping32.png"></span></td>
<td>Snapping<br/><i>esri_mapping_snappingOnButton</i><br/>            Turn snapping on or off for interactive tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_snappingOnButton2"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingToleranceTool32.png"></span></td>
<td>Use Snapping<br/><i>esri_mapping_snappingOnButton2</i><br/>            Turn snapping on or off for interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_snappingOptionsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOptions32.png"></span></td>
<td>Snapping Options<br/><i>esri_mapping_snappingOptionsButton</i><br/>Set additional snapping options.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Interactive Analysis<br/><i>esri_mapping_startInteractiveAnalysisButton</i><br/>            Choose and activate the current exploratory analysis tool.<br/>Condition: <i>esri_mapping_ViewingMode3DCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_steppedAppendTransitionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AnimSteppedTransition32.png"></span></td>
<td>Stepped<br/><i>esri_mapping_steppedAppendTransitionButton</i><br/>            This path will immediately cut between keyframes.<br/>Condition: <i>esri_mapping_mapPaneOrLayoutPane</i></td>
</tr>
<tr>
<td></td> 
<td>Discard Observations<br/><i>esri_mapping_streamingDataDiscardObservationsButton</i><br/>Clears all observations but does not stop the stream.<i></i></td>
</tr>
<tr>
<td></td> 
<td><i>esri_mapping_streamingDataPropertiesButton</i><br/>            Show layer's Streaming Data Properties.<br/>Condition: <i>esri_mapping_onlyStreamLayersSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Start Stream<br/><i>esri_mapping_streamingDataStartStreamButton</i><br/>Clears and starts the stream, when it is stopped.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Stop Stream<br/><i>esri_mapping_streamingDataStopStreamButton</i><br/>Stops the stream and captures a snapshot of the observations.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_styleSortByCategory"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td>
<td>By Category<br/><i>esri_mapping_styleSortByCategory</i><br/>Sort the style class items by their inherent order.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_styleSortByID"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortCustom32.png"></span></td>
<td>By ID<br/><i>esri_mapping_styleSortByID</i><br/>Sort the style class items by their inherent order.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_styleSortByName"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SortAscendingAZ32.png"></span></td>
<td>By Name<br/><i>esri_mapping_styleSortByName</i><br/>Sort the style class items alphabetically by name.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_StyleUnreferenceButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack32.png"></span></td>
<td>Remove<br/><i>esri_mapping_StyleUnreferenceButton</i><br/>Disconnect this style from the project. The style is not deleted.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_styleViewIcon"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewGallery32.png"></span></td>
<td>Icon<br/><i>esri_mapping_styleViewIcon</i><br/>View the style class items in a gridded gallery.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_styleViewList"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ViewDetails_B_32.png"></span></td>
<td>List<br/><i>esri_mapping_styleViewList</i><br/>View the style class items in a list to see long names.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_switchLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch32.png"></span></td>
<td>Switch Selection<br/><i>esri_mapping_switchLayerSelectionButton</i><br/>            Switch the selection making nonselected features selected.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_switchTableRecordSelection"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionSwitch16.png"></span></td>
<td>Switch<br/><i>esri_mapping_switchTableRecordSelection</i><br/>            Switch selected rows.<br/>Condition: <i>esri_mapping_allOidTablesSelectedCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Symbol Layers<br/><i>esri_mapping_symbolLayersButton</i><br/>            Enable symbol layer drawing for a feature layer.<br/>Condition: <i>esri_mapping_only2DFeatureLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_syncCenterAndScaleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncExtent32.png"></span></td>
<td>Center And Scale<br/><i>esri_mapping_syncCenterAndScaleButton</i><br/>            Link all views with the active view by centering on the same point and displaying at the same scale.Rotation of the linked views dynamically changes to match the rotation of the active view.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_syncCenterButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncCenter32.png"></span></td>
<td>Center<br/><i>esri_mapping_syncCenterButton</i><br/>            Link all views with the active view by centering on the same point. Scale does not change in the linked views.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_syncNoCenterButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericButtonNull32.png"></span></td>
<td>None<br/><i>esri_mapping_syncNoCenterButton</i><i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_SyncStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericOnlineSync16.png"></span></td>
<td>Sync<br/><i>esri_mapping_SyncStyleButton</i><br/>Open the style to view or modify its style items.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_syncTimeButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SyncTime32.png"></span></td>
<td>Time<br/><i>esri_mapping_syncTimeButton</i><br/>            Link the time extent for all map views.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_tangentSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingTangent32.png"></span></td>
<td>Tangent Snapping<br/><i>esri_mapping_tangentSnappingButton</i><br/>            Snap to the point of tangency on curved line or polygon segments when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td></td> 
<td>Text Symbol<br/><i>esri_mapping_textSymbolButton</i><br/>            Customize the appearance of your labels using advanced options.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_textSymbolMoreButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties32.png"></span></td>
<td>More ...<br/><i>esri_mapping_textSymbolMoreButton</i><br/>            Choose the text symbol for the selected label classes.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Use Service Cache<br/><i>esri_mapping_toggleImageServiceViewMode</i><br/>            A cached image service can be accessed as cache for quick display or this can be disabled to provide access to all dynamic capabilities of the image service.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_toolGeocodeTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td>
<td>Geocode Table<br/><i>esri_mapping_toolGeocodeTableButton</i><br/>Batch geocode selected table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Ungroup<br/><i>esri_mapping_ungroupSelectedLayerButton</i><br/>            Ungroup the layers and add them to the contents list at the same level as the former group layer.<br/>Condition: <i>esri_mapping_canUngroupLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_UpgradeStyleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericUpgrade16.png"></span></td>
<td>Upgrade<br/><i>esri_mapping_UpgradeStyleButton</i><br/>Upgrade style to current version<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_versionViewButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionManager32.png"></span></td>
<td>Version Manager<br/><i>esri_mapping_versionViewButton</i><br/>            Manage the data source versions.<br/>Condition: <i>esri_mapping_itemSelectedIsVersionableCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_vertexSnappingButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SnappingVertex32.png"></span></td>
<td>Vertex Snapping<br/><i>esri_mapping_vertexSnappingButton</i><br/>            Snap to the vertices of lines or polygons when using interactive map tools.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_mapping_viewDomePropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td>
<td>View Dome Properties<br/><i>esri_mapping_viewDomePropertiesButton</i><br/>            Open the properties for this view dome.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_viewshedPropertiesButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AttributesWindow32.png"></span></td>
<td>Viewshed Properties<br/><i>esri_mapping_viewshedPropertiesButton</i><br/>            Open the properties for this viewshed.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_wizardGeocodeTableButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeocodeAddressLocator32.png"></span></td>
<td>Use Wizard<br/><i>esri_mapping_wizardGeocodeTableButton</i><br/>Batch geocode current table.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomFullButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFullExtent16.png"></span></td>
<td>Zoom Full Extent<br/><i>esri_mapping_zoomFullButton</i><br/>            Zoom to the full extent of the data in the view.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToCandidateLocation"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomGeneric_B_32.png"></span></td>
<td>Zoom To<br/><i>esri_mapping_zoomToCandidateLocation</i><br/>            Zoom in and center the map on the selected candidate.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToLayerSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td>
<td>Zoom To Selection<br/><i>esri_mapping_zoomToLayerSelectionButton</i><br/>            Zoom to the selected features in this layer.<br/>Condition: <i>esri_mapping_selectionSupportedLayersSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToMakeVisibleButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomToMakeVisible32.png"></span></td>
<td>Zoom To Make Visible<br/><i>esri_mapping_zoomToMakeVisibleButton</i><br/>            Zoom to a scale at which this layer is visible.<i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectedKMLFeatures"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/KMLZoomToNode32.png"></span></td>
<td>Zoom to node<br/><i>esri_mapping_zoomToSelectedKMLFeatures</i><br/> Zooms to the selected KML nodes in the TOC. <i></i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectedLayersButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/LayerZoomTo32.png"></span></td>
<td>Zoom To Layer<br/><i>esri_mapping_zoomToSelectedLayersButton</i><br/>            Zoom to the extent of the selected layers.<br/>Condition: <i>esri_mapping_inValidGroupLayerSelectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_mapping_zoomToSelectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionZoomToSelected32.png"></span></td>
<td>Zoom To Selection<br/><i>esri_mapping_zoomToSelectionButton</i><br/>            Zoom to the selected features of all layers.<i></i></td>
</tr>
<tr>
<td><span title="esri_onlineItemAddToActiveMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Current Map<br/><i>esri_onlineItemAddToActiveMapButton</i><br/>            Add data to the active map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddAsGroundElevation"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add As Ground Elevation<br/><i>esri_projectItemAddAsGroundElevation</i><br/>            Add data to the active map.<br/>Condition: <i>esri_mapping_mapPane</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddToActiveMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To Current Map<br/><i>esri_projectItemAddToActiveMapButton</i><br/>            Add data to the active map.<br/>Condition: <i>esri_mapping_openProjectState</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddToNewDiagramMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/OpenDiagView32.png"></span></td>
<td>Add To New Diagram Map<br/><i>esri_projectItemAddToNewDiagramMapButton</i><br/>            Add data to a new diagram map.<br/>Condition: <i>esri_mapping_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddToNewMapButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To New Map<br/><i>esri_projectItemAddToNewMapButton</i><br/>            Add data to a new map.<br/>Condition: <i>esri_mapping_openProjectState</i></td>
</tr>
<tr>
<td><span title="esri_projectItemAddToNewSceneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/AddContent32.png"></span></td>
<td>Add To New Scene<br/><i>esri_projectItemAddToNewSceneButton</i><br/>            Add data to a new scene.<br/>Condition: <i>esri_mapping_openProjectState</i></td>
</tr>
<tr>
<td><span title="esri_subtypesview_commitButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br/><i>esri_subtypesview_commitButton</i><br/>            Save the modifications to the table.<br/>Condition: <i>esri_mapping_subtypesView_hasEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_designButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableSubtypeManager32.png"></span></td>
<td>Create/Manage<br/><i>esri_subtypeview_designButton</i><br/>            Open a dialog to create and manage subtypes in the layer or table.<br/>Condition: <i>esri_subtypes_canManageCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_domainsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableDomainsView32.png"></span></td>
<td>Domains<br/><i>esri_subtypeview_domainsButton</i><br/>            Open a view of the domains in the layer or table.<br/>Condition: <i>esri_mapping_subtypesPane</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editCopyButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_subtypeview_editCopyButton</i><br/>            Copy the selected subtypes to the clipboard.<br/>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editCutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_subtypeview_editCutButton</i><br/>            Cut the selected subtypes to the clipboard.<br/>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editDeleteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteBlack16.png"></span></td>
<td>Delete<br/><i>esri_subtypeview_editDeleteButton</i><br/>            Delete the selected subtypes.<br/>Condition: <i>esri_mapping_subtypesView_selectedCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editPasteButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste32.png"></span></td>
<td>Paste<br/><i>esri_subtypeview_editPasteButton</i><br/>            Paste the selected subtypes from the clipboard.<br/>Condition: <i>esri_mapping_subtypesView_copiedCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editRedo"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditRedo_B_32.png"></span></td>
<td>Redo<br/><i>esri_subtypeview_editRedo</i><br/>            Redo clipboard operation.<br/>Condition: <i>esri_mapping_subtypesView_redoCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_editUndo"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditUndo_B_32.png"></span></td>
<td>Undo<br/><i>esri_subtypeview_editUndo</i><br/>            Undo clipboard operation.<br/>Condition: <i>esri_mapping_subtypesView_undoCondition</i></td>
</tr>
<tr>
<td><span title="esri_subtypeview_fieldsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TableFieldsView32.png"></span></td>
<td>Fields<br/><i>esri_subtypeview_fieldsButton</i><br/>            Open a view of the fields in the layer or table.<br/>Condition: <i>esri_mapping_subtypesPane</i></td>
</tr>
<tr>
<td><span title="esri_versionview_ChangeToSelectedVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionChange32.png"></span></td>
<td>Change to Selected Version<br/><i>esri_versionview_ChangeToSelectedVersionButton</i><br/>            Set the map to the selected version of the data.<i></i></td>
</tr>
<tr>
<td><span title="esri_versionview_commitButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditingSaveEdits_B_32.png"></span></td>
<td>Save<br/><i>esri_versionview_commitButton</i><br/>            Apply changes to this version.<br/>Condition: <i>esri_license_hasStandardLicenseAndVersionsHaveEditsCondition</i></td>
</tr>
<tr>
<td><span title="esri_versionview_deleteVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed32.png"></span></td>
<td>Delete<br/><i>esri_versionview_deleteVersionButton</i><br/>            Delete selected row/version.<br/>Condition: <i>esri_mapping_versionsView_canDeleteCondition</i></td>
</tr>
<tr>
<td><span title="esri_versionview_newVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionCreate32.png"></span></td>
<td>New Version<br/><i>esri_versionview_newVersionButton</i><br/>            Adds a new version as a child of the selected version.<br/>Condition: <i>esri_mapping_versionsView_canAddNewAndReconcileCondition</i></td>
</tr>
<tr>
<td><span title="esri_versionview_reconcileVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionReconcilePost32.png"></span></td>
<td>Reconcile/Post<br/><i>esri_versionview_reconcileVersionButton</i><br/>            Reconcile and optionally post the selected version.<br/>Condition: <i>esri_mapping_versionsView_canReconcileAndPostCondition</i></td>
</tr>
<tr>
<td><span title="esri_versionview_refreshVersionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/VersionRefresh32.png"></span></td>
<td>Refresh Versions<br/><i>esri_versionview_refreshVersionButton</i><br/>            Refresh the versions in this view from the source.<i></i></td>
</tr>
<tr>
<td><span title="RGDBProjectItemSyncButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td>
<td>Sync<br/><i>RGDBProjectItemSyncButton</i><br/>Synchronize this geodatabase.<i></i></td>
</tr>
</table>
<h4><a id="taskassistant">TaskAssistant</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Editable<br/><i>esri_tasks_ContentsEditable</i><br/>Make this layer or table the only editable layer or table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Labelled<br/><i>esri_tasks_ContentsLabelled</i><br/>Make this layer the only labelled layer.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Selectable<br/><i>esri_tasks_ContentsSelectable</i><br/>Make this layer the only selectable layer.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Selected<br/><i>esri_tasks_ContentsSelected</i><br/>Make this layer or table the only selected layer or table.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Snappable<br/><i>esri_tasks_ContentsSnappable</i><br/>Make this layer the only snappable layer.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Visible<br/><i>esri_tasks_ContentsVisible</i><br/>Make this layer the only visible layer.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_Copy"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCopy16.png"></span></td>
<td>Copy<br/><i>esri_tasks_Copy</i><br/>Copy.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_Cut"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditCut16.png"></span></td>
<td>Cut<br/><i>esri_tasks_Cut</i><br/>Cut.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_Delete"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_tasks_Delete</i><br/>Delete.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_Designer"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td>
<td>Edit In Designer<br/><i>esri_tasks_Designer</i><br/>Edit the properties of the selected task item, task group, task or step.<br/>Condition: <i>esri_tasks_IsTaskFileLoadedCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_EditProjectTaskItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditTaskItemInDesigner16.png"></span></td>
<td>Edit In Designer<br/><i>esri_tasks_EditProjectTaskItem</i><br/>Edit the task item.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Exit Designer<br/><i>esri_tasks_ExitDesigner</i><br/>Exit Designer.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_ImportOpenTaskFile"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import And Open<br/><i>esri_tasks_ImportOpenTaskFile</i><br/>Import an esri task file (.esriTasks) and add it as a task item to the project.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_ImportTaskFile"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericImport16.png"></span></td>
<td>Import And Open...<br/><i>esri_tasks_ImportTaskFile</i><br/>Import an esri task file (.esriTasks) and add it as a task item to the project.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Move to Next Step<br/><i>esri_tasks_MoveToNextStep</i><br/>            Proceed to the next step.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewPalette"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewPalette16.png"></span></td>
<td>Create Palette<br/><i>esri_tasks_NewPalette</i><br/>New Palette.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewPaletteStep"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStepInPalette16.png"></span></td>
<td>Step in Palette<br/><i>esri_tasks_NewPaletteStep</i><br/>New Step in Palette.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewProjectTaskItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItemNew16.png"></span></td>
<td>New Task Item<br/><i>esri_tasks_NewProjectTaskItem</i><br/>Add a new task item to the project. A task item contains a set of tasks.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewStep"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewStep16.png"></span></td>
<td>Step<br/><i>esri_tasks_NewStep</i><br/>New Step.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewTask"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskNewTask16.png"></span></td>
<td>Task<br/><i>esri_tasks_NewTask</i><br/>New Task.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_NewTaskGroup"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskGroupNew16.png"></span></td>
<td>Task Group<br/><i>esri_tasks_NewTaskGroup</i><br/>New Task Group.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Open<br/><i>esri_tasks_OpenItem</i><br/>Open a task or task group.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_OpenProjectTaskItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskItem16.png"></span></td>
<td>Open<br/><i>esri_tasks_OpenProjectTaskItem</i><br/>View the task item.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_Paste"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EditPaste16.png"></span></td>
<td>Paste<br/><i>esri_tasks_Paste</i><br/>Paste.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_ProjectTaskFileProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_tasks_ProjectTaskFileProperties</i><br/>View the properties of the esri Task File.<br/>Condition: <i>esri_tasks_openProjectCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_ProjectTaskItemProperties"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericProperties16.png"></span></td>
<td>Properties<br/><i>esri_tasks_ProjectTaskItemProperties</i><br/>View the properties of the task item.<br/>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_RemoveProjectTaskItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Delete<br/><i>esri_tasks_RemoveProjectTaskItem</i><br/>Delete the task item.<br/>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Rename<br/><i>esri_tasks_Rename</i><br/>Rename.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Run Step<br/><i>esri_tasks_RunStep</i><br/>            Run the current step.<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_SaveAsTaskFile"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskFile32.png"></span></td>
<td>Task File<br/><i>esri_tasks_SaveAsTaskFile</i><br/>Save the current task item as a task file (.esriTasks).<br/>Condition: <i>esri_tasks_IsTaskFileLoadedExecuteOnlyCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Save As...<br/><i>esri_tasks_SendProjectTaskItemToFile</i><br/>Save the task item as a task file (.esriTasks).<br/>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td>
</tr>
<tr>
<td></td> 
<td>Email<br/><i>esri_tasks_SendProjectTaskItemToMail</i><br/>Export the task item to a task file and attach it to an open email.<br/>Condition: <i>esri_tasks_ExecuteOnlyCondition</i></td>
</tr>
<tr>
<td><span title="esri_tasks_ShareTaskItem"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskFile32.png"></span></td>
<td>Task Item<br/><i>esri_tasks_ShareTaskItem</i><br/>Share the open task item to your ArcGIS Organization or to a task file (.esriTasks).<i></i></td>
</tr>
<tr>
<td><span title="esri_tasks_ShowTasks"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/TaskAssistant32.png"></span></td>
<td>Tasks<br/><i>esri_tasks_ShowTasks</i><br/>Show the Tasks pane. Tasks are a set of preconfigured steps that guide you through a workflow. You can run tasks and configure task steps. Tasks can be used to implement best practice workflows, show correct workflows and improve overall software efficiency.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Skip Step<br/><i>esri_tasks_SkipStep</i><br/>            Skip the current step.<i></i></td>
</tr>
<tr>
<td></td> 
<td>Check For Updates<br/><i>esri_tasks_UpdateProjectTaskItem</i><br/>Check for updates to the task item.<br/>Condition: <i>esri_tasks_disabledCondition</i></td>
</tr>
</table>
<h4><a id="workflow">Workflow</a></h4>
<table class="tg table table-bordered table-striped">
<tr><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td></tr>
<tr>
<td></td> 
<td>Workflow Manager<br/><i>esri_workflow_addTaskFileContextMenuButton</i><br/>            Add the task item to the Workflow Manager repository.<br/>Condition: <i>esri_workflow_canAddTaskFileCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_assignToCurrentUser"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/UserArrow32.png"></span></td>
<td>Current User<br/><i>esri_workflow_assignToCurrentUser</i><br/>            Assign job to current user<br/>Condition: <i>esri_workflow_assignJobToSelfCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_bringJobOnlineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td>
<td>Bring Online<br/><i>esri_workflow_bringJobOnlineButton</i><br/>            Bring jobs back online.<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_bringJobsOnlineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobBringOnline32.png"></span></td>
<td>Bring Online<br/><i>esri_workflow_bringJobsOnlineButton</i><br/>            Bring jobs back online.<br/>Condition: <i>esri_workflow_onlineCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_canvas_fitToWindowButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ModelBuilderFullExtent32.png"></span></td>
<td>Fit To Window<br/><i>esri_workflow_canvas_fitToWindowButton</i><br/>            Fit workflow diagram to window so you can see all steps.<br/>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_canvas_panButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PanTool_B_16.png"></span></td>
<td>Pan<br/><i>esri_workflow_canvas_panButton</i><br/>            Pan in the workflow diagram.<br/>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomInButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomIn_B_16.png"></span></td>
<td>Zoom in<br/><i>esri_workflow_canvas_zoomInButton</i><br/>            Zoom in on the workflow diagram.<br/>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomOutButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ZoomFixedZoomOut_B_16.png"></span></td>
<td>Zoom out<br/><i>esri_workflow_canvas_zoomOutButton</i><br/>            Zoom out from the workflow diagram.<br/>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_canvas_zoomToCurStepButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Zoom-to-current-step-32.png"></span></td>
<td>Zoom to Current Step<br/><i>esri_workflow_canvas_zoomToCurStepButton</i><br/>            Zoom to current step.<br/>Condition: <i>esri_workflow_inWorkflowTabCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_clearAOI"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/SelectionClearSelected32.png"></span></td>
<td>Clear LOI<br/><i>esri_workflow_clearAOI</i><br/>            Clear the Location of Interest<i></i></td>
</tr>
<tr>
<td></td> 
<td>Clone Job<br/><i>esri_workflow_cloneJobButton</i><br/>            Clone the current job<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_closeJobButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobClose32.png"></span></td>
<td>Close<br/><i>esri_workflow_closeJobButton</i><br/>            Close workflow job(s).<br/>Condition: <i>esri_workflow_CloseJobEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_createAttachment"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClipNew32.png"></span></td>
<td>New Attachment...<br/><i>esri_workflow_createAttachment</i><br/>            Add a new attachment to the current job<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_createJobContextMenuFavorite"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarAdd32.png"></span></td>
<td>Add to Favorites<br/><i>esri_workflow_createJobContextMenuFavorite</i><br/>            Add Job Type to list of favorites<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_createJobContextMenuUnfavorite"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/FavoriteStarRemove32.png"></span></td>
<td>Remove from Favorites<br/><i>esri_workflow_createJobContextMenuUnfavorite</i><br/>            Remove Job Type from list of favorites<i></i></td>
</tr>
<tr>
<td></td> 
<td>Advanced...<br/><i>esri_workflow_createJobsGP</i><br/>            Open the Create New Jobs GP tool to provide more advanced options<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_defineAOIClose"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCancel32.png"></span></td>
<td>Close<br/><i>esri_workflow_defineAOIClose</i><br/>            Close the map and discard changes to Location of Interest<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_defineAOISaveAndClose"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericApply32.png"></span></td>
<td>Save and Close<br/><i>esri_workflow_defineAOISaveAndClose</i><br/>            Save changes to the Location of Interest and close the map<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_deleteJobsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJob32.png"></span></td>
<td>Delete Jobs<br/><i>esri_workflow_deleteJobsButton</i><br/>            Delete workflow job(s)<br/>Condition: <i>esri_workflow_DeleteJobsEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_deleteMapsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobMap32.png"></span></td>
<td>Delete Map<br/><i>esri_workflow_deleteMapsButton</i><br/>            Delete workflow job map(s)<br/>Condition: <i>esri_workflow_workflowDeleteMXDUserPrivilegeCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_deleteVersionsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/DeleteJobVersion32.png"></span></td>
<td>Delete Version<br/><i>esri_workflow_deleteVersionsButton</i><br/>            Delete workflow job version(s)<br/>Condition: <i>esri_workflow_DeleteVersionEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_executionExecute"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun32.png"></span></td>
<td>Execute Step<br/><i>esri_workflow_executionExecute</i><br/>            Execute the current workflow step<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_executionMarkAsComplete"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark32.png"></span></td>
<td>Mark Step Complete<br/><i>esri_workflow_executionMarkAsComplete</i><br/>            Mark the workflow step as complete<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_exportCSVButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export to CSV<br/><i>esri_workflow_exportCSVButton</i><br/>            Export workflow job(s) to a CSV file.<br/>Condition: <i>esri_workflow_ExportCSVEnabledCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_exportJobButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Job<br/><i>esri_workflow_exportJobButton</i><br/>            Export workflow job(s) to a JXL file.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_exportMap"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/ExportWorkflowMap32.png"></span></td>
<td>Map<br/><i>esri_workflow_exportMap</i><br/>            Export Map to Workflow Manager Database.<br/>Condition: <i>esri_workflow_ExportMapCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_exportQueryResultsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Query<br/><i>esri_workflow_exportQueryResultsButton</i><br/>            Export query results to a CSV file.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_exportReportButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobExport32.png"></span></td>
<td>Export Report<br/><i>esri_workflow_exportReportButton</i><br/>            Export report results to an HTML file.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_jobDependentOnRelationshipButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Dependent On<br/><i>esri_workflow_jobDependentOnRelationshipButton</i><br/>            View heirarchy of job relationships.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_jobDependentToRelationshipButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Dependent To<br/><i>esri_workflow_jobDependentToRelationshipButton</i><br/>            View heirarchy of job relationships.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_jobParentChildRelationshipButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobRelated32.png"></span></td>
<td>Parent Child Relationship<br/><i>esri_workflow_jobParentChildRelationshipButton</i><br/>            View heirarchy of job relationships.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_jobRefresh"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRefresh32.png"></span></td>
<td>Refresh<br/><i>esri_workflow_jobRefresh</i><br/>            Refresh the current job<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_manageAttachments"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/PaperClip32.png"></span></td>
<td>Manage Attachments<br/><i>esri_workflow_manageAttachments</i><br/>            Manage attachments from a dockable window.<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_openJobPropertiesDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/Job32.png"></span></td>
<td>Job Properties<br/><i>esri_workflow_openJobPropertiesDockPaneButton</i><br/>            Show the Job Properties pane.You can update multiple job properties at once.<br/>Condition: <i>esri_workflow_workflowPane</i></td>
</tr>
<tr>
<td><span title="esri_workflow_openWorkerDockPaneButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowPane32.png"></span></td>
<td>Workflow Pane<br/><i>esri_workflow_openWorkerDockPaneButton</i><br/>            Show the Workflow pane with jobs assigned to you and your group.<br/>Condition: <i>esri_workflow_workflowConnectionExistsState</i></td>
</tr>
<tr>
<td><span title="esri_workflow_subscribeToNotificationsButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/EmailUser32.png"></span></td>
<td>Subscribe<br/><i>esri_workflow_subscribeToNotificationsButton</i><br/>            Subscribe to workflow notifications.<br/>Condition: <i>esri_workflow_unimplementedCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_takeJobOfflineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td>
<td>Take Offline<br/><i>esri_workflow_takeJobOfflineButton</i><br/>            Take jobs offline.<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_takeJobsOfflineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/JobTakeOffline32.png"></span></td>
<td>Take Offline<br/><i>esri_workflow_takeJobsOfflineButton</i><br/>            Take jobs offline.<br/>Condition: <i>esri_workflow_onlineCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td>
<td>Add Workflow Connection<br/><i>esri_workflow_workflowConnectionButton</i><br/>            Add a connection to a Workflow Manager database to the project.<br/>Condition: <i>esri_workflow_canAddWorkflowConnectionCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuAddUserToGroupButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/User16.png"></span></td>
<td>Update Users and Groups<br/><i>esri_workflow_workflowConnectionContextMenuAddUserToGroupButton</i><br/>            Update the current user's profile and add the user to workflow groups.<br/>Condition: <i>esri_workflow_workflowConnectionOnlineAndAdminUserCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td>
<td>Add Workflow Connection<br/><i>esri_workflow_workflowConnectionContextMenuButton</i><br/>            Add a connection to a Workflow Manager database to the project.<br/>Condition: <i>esri_workflow_canAddWorkflowConnectionCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuDataWorkspaceLoginButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GeodatabaseConnection16.png"></span></td>
<td>Update Data Workspace Login<br/><i>esri_workflow_workflowConnectionContextMenuDataWorkspaceLoginButton</i><br/>            Update individual login for a data workspace<br/>Condition: <i>esri_workflow_workflowIndividualDataWorkspaceCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuOpenButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnection16.png"></span></td>
<td>Open Workflow Connection<br/><i>esri_workflow_workflowConnectionContextMenuOpenButton</i><br/>Open the workflow connection<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionContextMenuRemoveButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericDeleteRed16.png"></span></td>
<td>Remove<br/><i>esri_workflow_workflowConnectionContextMenuRemoveButton</i><br/>Remove workflow connection from the project<br/>Condition: <i>esri_worklflow_jobNotExecutingCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowConnectionOnlineButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkflowConnectionAdd32.png"></span></td>
<td>Add Workflow Server Connection<br/><i>esri_workflow_workflowConnectionOnlineButton</i><br/>            Add a connection to a Workflow server to the project.<br/>Condition: <i>esri_workflow_canAddOnlineWorkflowConnectionCondition</i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuCheckButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericCheckMark16.png"></span></td>
<td>Mark Step Complete<br/><i>esri_workflow_workflowDiagramContextMenuCheckButton</i><br/>            Mark the workflow step as complete<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuOpenStepHelp"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/HelpSystemBlue16.png"></span></td>
<td>Open Step Help<br/><i>esri_workflow_workflowDiagramContextMenuOpenStepHelp</i><br/>            Open Step Help.<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowDiagramContextMenuRunButton"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/GenericRun16.png"></span></td>
<td>Execute Step<br/><i>esri_workflow_workflowDiagramContextMenuRunButton</i><br/>            Execute the current workflow step<i></i></td>
</tr>
<tr>
<td></td> 
<td>Set as Current Step<br/><i>esri_workflow_workflowDiagramContextMenuSetCurrentButton</i><br/>            Set as Current Step.<i></i></td>
</tr>
<tr>
<td><span title="esri_workflow_workflowView"><img src="http://Esri.github.io/arcgis-pro-sdk/images/DAMLControl/WorkFlowConnection32.png"></span></td>
<td>Workflow View<br/><i>esri_workflow_workflowView</i><br/>            Show the Workflow view with jobs in a list and map based on selected criteria.<br/>Condition: <i>esri_workflow_isNotServerConnection</i></td>
</tr>
</table>

