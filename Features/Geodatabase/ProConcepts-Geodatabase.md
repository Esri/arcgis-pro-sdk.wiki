Functionality that uses the fine-grained Geodatabase API. Geodatabase API functionality is found in ArcGIS.Core.dll. The Geodatabase API is commonly used in conjunction with map exploration, map authoring, and editing.

```
Language:      C# and Visual Basic
Subject:       Geodatabase
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/30/2016
ArcGIS Pro:    1.4
Visual Studio: 2013, 2015
```

<!-- Do not remove this sub-title -->
####In this topic

<!-- TO DO: Create a list of relative links for the sub-topics in this section.  For example:-->

* [Architecture] (#architecture)<br>
* [Datastore](#datastore)<br>
  * [Geodatabase] (#geodatabase)<br>
	* [QueryDef] (#querydef) <br>
	* [QueryTable] (#querytable) <br>
  * [Database] (#database)
    * [Query layers] (#query-layers)
  * [FeatureService] (#featureservice)<br>
  * [Shapefile] (#shapefile)<br>
    * [ObjectIDs vs FeatureIDs] (#objectids-vs-featureids)
    * [Field and index restrictions] (#field-and-index-restrictions)
* [Working with feature data](#working-with-feature-data)<br>
  * [Datasets](#datasets)<br>
    * [Table] (#table) <br>
    * [Feature class] (#feature-class) <br>
    * [Feature dataset] (#feature-dataset) <br>
    * [Relationship class] (#relationship-class) <br>
      * [Relationship classes in a feature service] (#relationship-classes-in-a-feature-service) <br>
    * [Attributed relationship classes] (#attributed-relationship-class) <br>
      * [Attributed relationship classes in a feature service] (#attributed-relationship-classes-in-a-feature-service)
  * [Definitions](#definitions)<br>
  * [Fields](#fields)<br>
  * [Domains](#domains)<br>
  * [Subtypes](#subtypes)<br>
  * [Querying data] (#querying-data)<br>
    * [QueryFilter] (#queryfilter)<br>
    * [Where clause] (#where-clause)<br>
    * [Selection] (#selection)<br>
    * [Search] (#search)<br>
      * [Working with rows and features] (#working-with-rows-and-features)
      * [Recycling] (#recycling)
    * [SQL Syntax] (#sql-syntax) <br>
	* [Joins] (#joins) <br>
	* [When to use different query constructs] (#when-to-use-different-query-constructs) <br>
  * [Versioning](#versioning) <br>
  * [Working with relationship classes] (#working-with-relationship-classes) <br>
  * [Attachments](#attachments) <br>
    * [Adding attachments] (#adding-attachments) <br>
    * [Accessing attachments] (#accessing-attachments) <br>
    * [Updating attachments] (#updating-attachments) <br>
    * [Deleting attachments] (#deleting-attachments) <br>
* [Editing datastores] (#editing-datastores) <br>
  * [Editing in add-in mode] (#editing-in-addin-mode) <br>
  * [Editing in stand-alone mode] (#editing-in-standalone-mode) <br>
* [MCT exclusions] (#mct-exclusions)
* [Known issues] (#known-issues)<br>

<!--   * [Archiving](#archiving) <br>-->
<!-- [Topologies](#topologies) <br>-->

<!-- Do not delete the asterisk. It is a line formatting. -->

***

<!-- TO DO: Write your concept content here. Use the tool bar at the top of this wiki editor to create links, images, code blocks, formatting, etc.--> 
<!-- Refer to https://devtopia.esri.com/ArcGISPro-SDK/knowledge-base/wiki/ArcGIS-Pro-SDK-Contribution-Guide for detailed help on working on these pages. -->

### Architecture

* The [ArcGIS.Core.Data API] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6813.html) is a DML-only (Data Manipulation Language) API. This means that all schema creation and modification operations such as creating tables and feature classes, creating and modifying fields, enabling attachments, and so on, need to be performed using the [Geoprocessing API](ProConcepts-Geoprocessing).

* Almost all of the methods in the ArcGIS.Core.Data API should be called on the MCT. The triple-slash documentation on the methods that need to run on the MCT are specified as such. These method calls should be wrapped inside the QueuedTask.Run call. Failure to do so will result in [ConstructedOnWrongThreadException] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic12.html) being thrown.

* To determine whether the lock on the file system (in the case of file geodatabases) and active connections (in the case of enterprise geodatabases) should be maintained, the API checks if there are any objects being used. Since this is a pure .NET SDK, the garbage collection disposes of objects that are out of scope. However, as [MSDN] (https://msdn.microsoft.com/en-us/library/ee787088(v=vs.110).aspx#the_managed_heap) explains, "The intrusiveness (frequency and duration) of garbage collections is the result of the volume of allocations and the amount of survived memory on the managed heap." Thus, garbage collection frequency being indeterministic can cause the locks and connections to be released depending on when garbage collection runs. It is advisable to either use using blocks with ArcGIS.Core.Data objects or call Dispose on the objects after processing the data from the objects is complete. If Dispose is not called explicitly, there is no major harm done. The garbage collector will call Dispose before reclaiming memory. This is recommended for users who want maximum control of connections and file system locks.


### Datastore

A [datastore] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html) is a container of spatial and non-spatial datasets, such as feature classes, raster datasets, and tables.

In the ArcGIS.Core.Data API, [Datastore] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html) is an abstract class that represents any object that serves as a container for datasets. Currently, only [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) inherits from [Datastore] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html), supporting the file geodatabase and enterprise geodatabase Datastore types. In future releases, more classes inheriting from Datastore may be added.

>Note: Datastore is an abstraction that is conceptually equivalent to Workspace in the ArcObjects API.

#### Geodatabase

Conceptually, an ArcGIS geodatabase is a collection of geographic datasets of various types held in a common file system folder, administered by a REST service or a multiuser relational DBMS (such as Oracle, Microsoft SQL Server, PostgreSQL, or IBM DB2). Geodatabases come in many sizes, have varying numbers of users, and can scale from small, single-user databases built on files up to larger workgroup, department, and enterprise geodatabases accessed by many users.

<img src="http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/GeodatabaseDiagram.PNG" align="center" height="600" width="1200" ></a>

In the ArcGIS.Core.Data API, the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) class represents the native data structure for ArcGIS and is the primary data format used for editing and data management. While ArcGIS works with geographic information in numerous geographic information system (GIS) file formats, it is designed to work with and leverage the capabilities of the geodatabase.

File geodatabases and enterprise geodatabases can be opened using the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) class. Given a path to the file geodatabase or an SDE file, a [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object can be obtained as follows:

```C#
ArcGIS.Core.Data.Geodatabase fileGeodatabase = new Geodatabase(@"path\to\the\file\geodatabase");
ArcGIS.Core.Data.Geodatabase enterpriseGeodatabase = new Geodatabase(@"path\to\the\sde\file");
````

If the details of the connection to the enterprise geodatabase are known, a Geodatabase object can be obtained as follows:

```C#
//SQL Server
ArcGIS.Core.Data.ConnectionProperties connectionProperties = new ConnectionProperties
										 {
										   AuthenticationMode = AuthenticationMode.DBMS,
										   DBMS = EnterpriseDatabaseType.SQLServer,
										   Instance = "machineName\\instanceName",
										   Database = "databaseName",
										   User = "username",
										   Password = "Not1234",
										   Version = "dbo.DEFAULT"
										 };
ArcGIS.Core.Data.Geodatabase enterpriseGeodatabase = new Geodatabase(connectionProperties);
```

Another way of obtaining the Geodatabase object is through [ArcGIS.Core.Data.Table.GetDatastore()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6963.html). This returns the [ArcGIS.Core.Data.Datastore] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html) reference. If the underlying datastore is a geodatabase, you can cast it to a Geodatabase to access the Geodatabase interface.

##### QueryDef

QueryDef is a construct that allows for querying the Geodatabase Datastore to obtain a cursor. QueryDefs can be used to generate a cursor from a single table based on a query with a where clause, prefix clause, postfix clause, subfields, and the table on which the query should be executed. They can also be used to create a join between two or more tables within the geodatabase.

The [QueryDef] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14111.html) class provides the properties to specify the [query details] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14113.html). The [Evaluate] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14110.html) method on the Geodatabase class takes a QueryDef object and returns the [RowCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7621.html) providing access to the rows that satisfy the query. The Evaluate method also has a Boolean parameter to specify whether recycling should be used while returning the successive rows from the cursor.

```C#
      QueryDef queryDef = new QueryDef
      {
        Tables = "mdcTTHighways",
        WhereClause = "TYPE = 'Paved Undivided'",
      };

      using (RowCursor rowCursor = geodatabase.Evaluate(queryDef, false))
      {
        while (rowCursor.MoveNext())
        {
          using (Row row = rowCursor.Current)
          {
            Feature feature = row as Feature;
            Geometry shape = feature.GetShape();

            String type = Convert.ToString(row["TYPE"]); //will be "Paved Undivided" for each row
            try
            {
              Table table = row.GetTable(); //Will always throw exception
            }
            catch (NotSupportedException exception)
            {
              //Handle not supported exception
            }
          }
        }
      }
```

The following are some things to consider when performing a QueryDef evaluation:

* There cannot be more than one columns of the same name in the subfields in the QueryDef for enterprise geodatabases. This will throw a GeodatabaseEnterpriseException with the message "Only one spatial column is allowed for this operation."
* Field Aliases are not supported in the Subfields property on the QueryDef.
* When there is a Shape field specified in the subfields, the objects returned from the [RowCursor.Current] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7629.html) are Feature objects.
* When there is a join involved, only the Shape field of the left side table in the join is supported for QueryDef evaluation.

> Note: Since geometries are [immutable] (ProConcepts-Geometry#immutable-geometries), they are managed by the .NET Garbage Collector. They are not recyclable in the same sense as Row, which implements IDisposable (recycling expects that the processing for the object is completed before the memory is reclaimed, and this becomes impossible in a multithreaded environment since it can be used concurrently). In future releases, support may be added for recycling geometries.

##### QueryTable

Query tables are virtual tables that represent queries involving one or more tables from the same geodatabase. When the query table is created, it is returned as a read-only table or feature class depending on whether or not a shape column is involved. Some of the intended primary uses for the query table are adding the query table to the map as a layer, used as any other read-only table or feature class to perform a search to obtain a row cursor, and using the table to work with geoprocessing analysis tools. Selections are not supported on enterprise geodatabases. When added to the map, query tables are persisted within the project when saved. If changes are made to the tables involved in the query, they are reflected in the query table since it is a virtual table.

To create a query table, the first step is to create a QueryDef. See [QueryDef] (#querydef) for more information about obtaining a QueryDef. Once a QueryDef is available, a [QueryTableDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14547.html) is created using the QueryDef. In addition to the QueryDef, the name of the query table, a comma-delimited list of key fields to manufacture the ObjectID, and a Boolean property, MakeCopy, to be used when the key fields cannot be specified, are also available on the QueryTableDescription. When MakeCopy is set to true and the key fields are not set, a local copy of the data on the client is created to generate the query table. Finally, the QueryTableDescription is used to obtain an ArcGIS.Core.Data.Table by invoking the [Geodatabase.OpenQueryTable(QueryTableDescription)] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14519.html).

```C#
using (ArcGIS.Core.Data.Geodatabase geodatabase = new Geodatabase("path\\to\\gdb"))
{
  QueryDef queryDef = new QueryDef
  {
	Tables = "CommunityAddress JOIN MunicipalBoundary on CommunityAddress.Municipality = MunicipalBoundary.Name",
	SubFields = "CommunityAddress.OBJECTID, CommunityAddress.Shape, CommunityAddress.SITEADDID, CommunityAddress.ADDRNUM, CommunityAddress.FULLNAME, CommunityAddress.FULLADDR, CommunityAddress.MUNICIPALITY, MunicipalBoundary.Name, MunicipalBoundary.MUNITYP, MunicipalBoundary.LOCALFIPS",
  };

  QueryTableDescription queryTableDescription = new QueryTableDescription(queryDef)
  {
	Name = "CommunityAddrJounMunicipalBoundr",
	PrimaryKeys = geodatabase.GetSQLSyntax().QualifyColumnName("CommunityAddress", "OBJECTID")
  };
  Table queryTable = geodatabase.OpenQueryTable(queryTableDescription);
}
```

#### Database

The [Database] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6911.html) Datastore represents an enterprise database or a [SQLite database] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6919.html). It provides access to database capabilities such as opening tables and feature classes, obtaining definitions, listing tables, and so on, but it does not support geodatabase functionality such as versioning, archiving, validation, relationship classes, and so on. In essence, an enterprise geodatabase could be opened through the Database Datastore, but it would only provide access to the capabilities associated with the database.

Database Datastore can be opened using the Database constructor, which takes either the [DatabaseConnectionProperties] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6942.html) or the [SQLiteConnectionPath] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7688.html) method.

DatabaseConnectionProperties specifies the enterprise database platform (specified by the [EnterpriseDatabaseType] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6819.html) enum), and the connection details specific to that platform can be specified using the properties on DatabaseConnectionProperties. 

```C#
//SQL Server
DatabaseConnectionProperties databaseConnectionProperties = new DatabaseConnectionProperties(EnterpriseDatabaseType.SQLServer)
{
  AuthenticationMode = AuthenticationMode.DBMS,
  Instance = "machine\\instance",
  Database = "database",
  User = "username",
  Password = "password"
};
Database database = new Database(databaseConnectionProperties); 
```

SQLiteConnectionPath accepts a Uri to the SQLite database file location.

```C#
SQLiteConnectionPath sqLiteConnectionPath = new SQLiteConnectionPath(new Uri("path\\to\\sqlite\\file"));
Database database = new Database(sqLiteConnectionPath);
```

##### Query layers

A query layer allows the results of a SQL query to be accessed as a read-only table or feature class. The following steps are used to create a query layer:

1. Create a [QueryDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7517.html) using [Database.GetQueryDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6923.html). QueryDescription is described in more detail later in this section.
2. Modify the QueryDescription (may not be required, depending on the query) with details such as object ID columns, shape type, SR ID, and spatial reference.
3. Pass the QueryDescription to the [Database.OpenTable] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6928.html) to get a table or feature class representing a query layer

One requirement of a query layer is that it must have a unique ID. This can be a natural unique ID (an existing field used as the Object ID in ArcGIS) or a mapped unique ID (a virtual field created by mapping the values of one or more existing fields to an integer). The results of a query must have one of the following:

* A non-nullable integer field (a natural unique ID)
* A combination of one or more integer, string, or GUID fields that result in a unique tuple (a mapped unique ID)

In the following table, a query result with a string field and an integer field that are not individually unique but form unique tuples (and contain no null values) can be used for ID mapping:

| County        | State         |  ESRI_OID  |
| ------------- |:-------------:|:----------:|
| Adams         | Colorado      | 0          |
| Adams         | Ohio          | 1          |
| Addison       | Vermont       | 2          |

The following requirements and restrictions apply:

* Uniqueness—If a single field is used (natural or mapped), all values must be unique. If multiple fields are used, the tuples in each row must be unique. If non-unique values are used for mapping, no error will be raised, but unexpected behavior can occur and analysis results may be incorrect.
* No null values—If a mapped ID is used, none of the fields used to create the ID can contain a null value. If a null value is used, an error will occur during mapping.
* Negative natural values—If a natural unique ID is used, the field should not contain negative values. Rows with a natural unique ID less than 0 are ignored.
* Geometry fields—A geometry field is not required; a maximum of one geometry field can be in the result set.

One special case to keep in mind is multiple geometry types in the same shape field. This is generally not valid in ArcGIS Pro, but a query layer can be created by specifying that only rows of one type should be used. For example, if there are both point and polygon geometries in the shape column, the [QueryDescription.SetShapeType(GeometryType)] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7527.html) method can be used to specify which geometry type should be considered for this query layer.

A QueryDescription is an intermediate object used in the creation of a table or feature class representing a query layer. As explained previously, a QueryDescription is obtained from the [Database.GetQueryDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6923.html) method. This method auto-detects the properties of the query description if possible. For example, if a non-nullable integer field is found in the query result, the [QueryDescription.IsObjectIDMappedColumnRequired()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7530.html) will be false and the [QueryDescription.GetObjectIDColumnName()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7523.html) specifies the integer field selected. When ID mapping is required and an appropriate mapping field cannot be determined automatically, the [QueryDescription.IsObjectIDMappedColumnRequired()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7530.html) will be true and the [QueryDescription.SetObjectIDFields()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7532.html) must be used to specify the mapped unique ID before it can be used to create a query class.

The GetQueryDescription method has the following three overloads:

* GetQueryDescription(string)—If the query layer should be created with all the fields of a database table with default inferrences for parameters such as ShapeType, SpatialReference, and son on.
* GetQueryDescription(ArcGIS.Core.Data.Table)—Given a reference to an ArcGIS.Core.Data.Table, this method can be used to discover the parameters of the corresponding query layer represented by the Table reference. This can also be useful to customize the query description before creating another table or feature class representing another query layer.
* GetQueryDescription(string, string)—When a query layer with custom fields or joins between multiple tables is needed, the first parameter to this method is the string that specifies the required query and the second parameter is the name of the table.

The QueryDescription object defines several getters that can be used to determine what the query result will look like; for example, the [QueryDescription.GetFields()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7522.html) method returns a read-only list for the query result. It also defines the following getters/setters that can be used to define how the query layer will be created:

* GetSpatialReference/SetSpatialReference—The spatial reference that will be applied to the feature class when it is created; to define a spatial reference, the SetSpatialReference method should be used.
* GetShapeType/SetShapeType—The type of geometry found in the shape field. If the shape field contains multiple geometry types, setting this property specifies which subset of rows will be retrieved from the query class (only rows matching a single geometry type can be used).
* GetObjectIDFields/SetObjectIDFields—If a natural ID column is found, GetObjectIDFields will return its name. If mapping is required, the SetObjectIDFields method should be used to specify the field(s) to use.
* GetSRID/SetSRID—The SRID corresponding to the spatial reference that will be applied to the feature class when it is created; to specify an SRID, SetSRID should be used.

#### FeatureService

The [FeatureService] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7049.html) class represents a feature service and provides access to the datasets contained in the feature service. The FeatureService constructor takes a [ServiceConnectionProperties] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7642.html) object, which specifies the URL to the feature service and, optionally, the credentials to connect to the feature service. Whether the credentials are required depends on the feature service deployment type.

The three kinds of environments in which feature services can be hosted are as follows:
* Feature services hosted on ArcGIS Online
* Feature services hosted on ArcGIS Server federated with Portal for ArcGIS
* Feature services hosted on ArcGIS Server (without federation)

For feature services hosted on ArcGIS Online, the feature service connection uses the ArcGIS Online credentials with which the user signed in on ArcGIS Pro. In the case of feature services hosted on ArcGIS Server federated with Portal for ArcGIS, the credentials must be specified by the user when adding the Portal for ArcGIS connection in ArcGIS Pro. For additional details, see [Add a portal connection] (http://pro.arcgis.com/en/pro-app/help/projects/manage-portal-connections-from-arcgis-pro.htm#GUID-E2EB9576-E70B-4878-9541-E411D9AF56A2). 

```C#
var serviceConnectionProperties = new ServiceConnectionProperties(new Uri("http://federated-server.com/server/rest/services/Hosted/CampusEditing/FeatureServer"));
FeatureService featureService = new FeatureService(serviceConnectionProperties);
```

For feature services hosted on an ArcGIS server (which is not federated with Portal for ArcGIS), the credentials must be passed in by assigning them to the User and Password properties on the ServiceConnectionProperties object.

```C#
var serviceConnectionProperties = new ServiceConnectionProperties(new Uri("https://non-federated-server.com/arcgis/rest/services/UnitedStatesWest/FeatureServer"))
{
  User = "username",
  Password = "password",
};
FeatureService featureService = new FeatureService(serviceConnectionProperties);
```

#### Shapefile

A shapefile is a simple, non-topological format for storing the geometric location and attribute information of geographic features. Geographic features in a shapefile can be represented by points, lines, or polygons (areas). The datastore containing shapefiles can also contain dBASE tables, which can store additional attributes that can be joined to a shapefile's features.

The only data types supported by Shapefile Datastore are [tables] (#table) and [feature classes] (#feature-class). Other than feature classes and tables, most dataset types are not supported by ShapeFile Datastore. For example, neither [relationship classes] (#relationship-class) nor [feature datasets] (#feature-dataset) can be opened in Shapefile Datastores, and, by extension, neither can datasets that require feature datasets (such as topologies and geometric networks).

The following include some limitations you should take into consideration:

* Alias and model names are not supported (this includes datasets as well as fields).
* Length and area fields are not maintained for shapefiles.
* Annotation feature classes and dimension feature class are not supported.
* QueryDefs are not supported.
* Domains and rules are not supported.
* Shapefiles cannot have only z-values. 
* DateTime field values in shapefiles are not true DateTime values; rather, they are only Date values. If a DateTime value is stored in a shapefile DateTime field, the date portion of the value will be maintained correctly, but the time value will not. To model DateTime values in shapefiles, create one or more additional fields to store the time portion of the value. For example, one field could be used to store the number of seconds since midnight, or three fields could be used to store hours, minutes, and seconds separately.
* Null values are not supported by shapefiles. One approach to working around this is to represent nulls using values that would not typically occur in the data. For example, in a shapefile containing cities, a value of –9999 could be used to represent a null (unknown) population.
* Index names are not maintained on shapefiles. They will have the same name as the fields on which they were created.
* The Validate method on the Table/FeatureClass is not supported.
* The Differences method on the Table/FeatureClass is not supported.

A [Shapefile] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7670.html) Datastore can be opened using the constructor and passing in a [DirectoryInfo] (https://msdn.microsoft.com/en-us/library/system.io.directoryinfo(v=vs.110).aspx) object that points to the directory containing the shapefiles to be accessed.

The [OpenTable] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7678.html) method can be used to open a Table or FeatureClass. The OpenTable mthod can be called with or without the file extension. If the OpenTable method is called for a .shp file, the object returned is a FeatureClass and can be cast to a FeatureClass reference. If the OpenTable method is called on a .dbf file (in the absence of a corresponding .shp file), the object returned is a Table object.

To obtain metadata about the Shapefile FeatureClass or Table, the [GetDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7677.html) method can be used to obtain the [Definition](#definitions), which provides details such as the fields, indexes, feature class name, object ID field name, and so on. The methods on the Definition class obtained from the Shapefile feature class that are not supported are as follows:

* GetAliasName
* GetModelName
* GetCreatedAtField
* GetCreatorField
* GetDefaultSubtypeCode
* GetSubtypeField
* GetSubtypes
* GetEditedAtField
* GetEditorField
* GetGlobalIDField
* HasGlobalID
* IsEditorTrackingEnabled
* IsTimeInUTC
* GetAreaField
* GetLengthField

```C#
      var shapeFilesDirectory = new DirectoryInfo("path\\to\\shapefiles\\directory");
      Shapefile shapefile = new Shapefile(shapeFilesDirectory);

      FeatureClass footPrints = shapefile.OpenTable("BuildingFootprints") as FeatureClass;
      FeatureClass easements = shapefile.OpenTable("Easements.shp") as FeatureClass; //The name can be provided with or without the extension
      TableDefinition easementsDefinition = shapefile.GetDefinition("Easements");
```

##### ObjectIDs vs FeatureIDs

Shapefiles always contain a Feature ID (FID) field that can generally be used in the same way as an ObjectID. For example, [Selection] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7630.html) objects created from feature classes obtained from shapefiles use FIDs in lieu of ObjectIDs. As with ObjectIDs, FIDs cannot be edited, and the value of IField.Type for FID fields returns a value of esriFieldTypeOID.

The major difference between ObjectIDs and FIDs is that whereas ObjectIDs are permanent identifiers of a feature or row in a geodatabase, FIDs simply represent the current (zero-based) position of a feature or a row in a shapefile. This means that a feature can have different FIDs from one session to the next, even if it has not been modified in any way.

Consider a shapefile with an integer field and three point features as shown in the following table:

| Feature ID    | Object ID     |
| ------------- |:-------------:|
| 0             | 0             |
| 1             | 1             |
| 2             | 2             |

If the feature with an FID of 1 is deleted after edits are stored, the shapefile's attribute table will be changed as shown in the following table:

| Feature ID    | Object ID     |
| ------------- |:-------------:|
| 0             | 0             |
| 1             | 2             |

When a workflow requires that features have a static identifier, use an integer field other than the FID field.

##### Field and index restrictions

Shapefiles are restricted in the types of fields that can be used relative to a geodatabase. For example, the following field types are not supported:
* Globally unique identifier (GUID)
* GlobalID
* Binary large object (BLOB)
* Raster

Additionally, field names are restricted to 10 characters, and, as previously mentioned, alias and model names are not supported.

### Working with feature data

#### Datasets

The [Dataset] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6958.html) abstract class represents any entity in ArcGIS Pro that is a meaningful and coherent collection of data. For example, [ArcGIS.Core.Data.Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) inherits from Dataset and represents a collection of data that conforms to a specified schema (for example, each row has the same fields).

The five current classes that represent Dataset entities and inherit from Dataset are described below.

##### Table

[Tables] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) are a type of dataset containing zero or more rows with one or more columns (or fields). All rows in a table have the same columns and a single value (or no value) associated with each column.

In the geodatabase, attributes are managed in tables based on the following simple, yet essential, relational data concepts:

* Tables contain rows.
* All rows in a table have the same columns.
* Each column has a data type, such as integer, decimal number, character, or date.
* A series of relational functions and operators (such as SQL) is available to operate on the tables and their data elements.

<img src="http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/Table.PNG" align="center" />

In the ArcGIS.Core.Data API, [Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) objects can be obtained in the following ways:

* From the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object:

```C#
ArcGIS.Core.Data.Table table = geodatabase.OpenDataset<ArcGIS.Core.Data.Table>("TableName");
```

* From the [FeatureService] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7049.html) object:
Since the feature service datasets are identified via IDs, the OpenDataset<T> on the FeatureService accepts an integer representing the ID or a string representation of the ID for the table.
```C#
ArcGIS.Core.Data.Table tableFromAliasName = featureService.OpenDataset<ArcGIS.Core.Data.Table>("TableAlias");
ArcGIS.Core.Data.Table tableFromID = featureService.OpenDataset<ArcGIS.Core.Data.Table>(2);
```

* From the [FeatureLayer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11584.html) object:

```C#
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
    ArcGIS.Core.Data.Table table = (selectedLayer as FeatureLayer).GetTable();
}
```

* From the [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) object:

```C#
ArcGIS.Desktop.Editing.Events.RowChangedEvent.Subscribe(args =>
{
    ArcGIS.Core.Data.Row row = args.Row;
    ArcGIS.Core.Data.Table table = row.GetTable();
}
```


##### Feature class

[Feature classes] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html) are homogeneous collections of common features, each having the same spatial representation—such as points, lines, or polygons—and a common set of attribute columns—for example, a line feature class for representing a road centerline. In ArcGIS Pro, the currently supported feature classes that are commonly used in the geodatabase are points, lines, and polygons.

In the following images, points, lines, and polygons are used to represent three datasets for the same area: park and recreation area locations as points, roads as lines, and facility sites as polygons

<img src="http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/FeatureClass.png" align="center" />

In the ArcGIS.Core.Data API, the [FeatureClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html) class inherits from the [Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) class. Obtaining [FeatureClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html) objects is similar to obtaining [Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) objects as shown in the following examples:

* From the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object:

```C#
ArcGIS.Core.Data.FeatureClass table = geodatabase.OpenDataset<ArcGIS.Core.Data.FeatureClass>("FeatureClassName");
```

* From the [FeatureService] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7049.html) object:
Since the feature service datasets are identified via IDs, the OpenDataset<T> on the FeatureService accepts an integer representing the layer ID or a string representation of the layer ID.
```C#
ArcGIS.Core.Data.FeatureClass featureClassFromAliasName = featureService.OpenDataset<ArcGIS.Core.Data.FeatureClass>("LayerAlias");
ArcGIS.Core.Data.FeatureClass featureClassFromID = featureService.OpenDataset<ArcGIS.Core.Data.FeatureClass>(2);
```

* From the [FeatureLayer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11584.html) object:

```C#
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
    ArcGIS.Core.Data.Table table = (selectedLayer as FeatureLayer).GetTable();
    if(table is FeatureClass)
    {
          ArcGIS.Core.Data.FeatureClass featureClass = table as FeatureClass;
    }
}
```

* From the [Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html) object:

```C#
ArcGIS.Desktop.Editing.Events.RowChangedEvent.Subscribe(args =>
{
    ArcGIS.Core.Data.Row row = args.Row;
    if(row is Feature)
    {
        ArcGIS.Core.Data.FeatureClass featureClass = row.GetTable() as FeatureClass;
    }
}
```

###### Opening FeatureClass as a table

You can open a [FeatureClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html) object using the following code:

```C#
ArcGIS.Core.Data.Table table = geodatabase.OpenDataset<ArcGIS.Core.Data.Table>("FeatureClassName");
```
The table is an ArcGIS.Core.Data.Table reference, but in reality, it's an ArcGIS.Core.Data.FeatureClass object. You could cast the table reference as a FeatureClass, and the cast would work as expected.

##### Feature dataset

A feature dataset is a collection of related feature classes that share a common coordinate system. Feature datasets are used spatially. Their primary purpose is to organize related feature classes into a common dataset for building a topology, a network dataset, or a terrain dataset. Rather than storing data, it acts as a container for other datasets and maintains the extent of its contained datasets and a common spatial reference.

The [ArcGIS.Core.Data.FeatureDataset] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7032.html) object can only be obtained from the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object.

```C#
ArcGIS.Core.Data.FeatureDataset FeatureDataset = geodatabase.OpenDataset<ArcGIS.Core.Data.FeatureDataset>("FeatureDatasetName");
```

##### Relationship class

A GIS integrates information about various types of geographic and non-geographic entities, many of which can be related.

* Geographic entities can relate to other geographic entities. For example, a building can be associated with a parcel.
* Geographic entities can relate to non-geographic entities. For example, a parcel of land can be associated with an owner.
* Non-geographic entities can relate to other non-geographic entities. For example, a parcel owner can be assigned a tax code.

Relationship classes in the geodatabase manage the associations between objects in one dataset (feature class or table) and objects in another. Objects at either end of the relationship can be features with geometry or records in a table.

Relationship classes help validate, and in some cases ensure, referential integrity. For example, the deletion or modification of one feature could delete or alter a related feature. Furthermore, a relationship class is stored in the geodatabase, which makes it accessible to anyone who uses the geodatabase. Relationship classes support the following cardinalities:

* One-to-one
* One-to-many 
* Many-to-many

Note: The many-to-many relationship classes are considered attributed relationship classes. They can still be opened as relationship classes, but they can also be opened as attributed relationship classes.

<img src="http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Geodatabase/RelationshipClass.png" align="center" />

The [ArcGIS.Core.Data.RelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7565.html) object can only be obtained from the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object.

```C#
ArcGIS.Core.Data.RelationshipClass relationshipClass = geodatabase.OpenDataset<ArcGIS.Core.Data.RelationshipClass>("RelClassName");
```
For more information on working with relationship classes, see [Working with relationship classes] (#working-with-relationship-classes).

###### Relationship classes in a feature service

Since relationship classes without a backing table are not first class entities in feature services, they do not have IDs or aliases assigned to them. Therefore, the only way to open non-attributed relationship classes is to specify the origin and destination layers that are involved in the relationship class.

To open relationship classes in a feature service, the [FeatureService.OpenRelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7062.html) method takes either a pair of integers representing the origin and destination layer IDs or a pair of strings representing layer IDs of the origin and destination layers. The first parameter is the origin layer ID or layer alias and the second parameter is the destination layer ID or the layer alias. The return value is an IReadOnlyList of Relationship class objects, because there could be more than one relationship between the specified layers. Note that the order of the parameters makes a difference as to what relationship classes are returned.

```C#
IReadOnlyList<ArcGIS.Core.Data.RelationshipClass> srcToDestRelClasses = featureService.OpenRelationshipClass(0, 2));
IReadOnlyList<ArcGIS.Core.Data.RelationshipClass> destToSrcRelClasses = featureService.OpenRelationshipClass(2, 0)); //Not the same as above
IReadOnlyList<ArcGIS.Core.Data.RelationshipClass> srcToDestAliasRelClasses = featureService.OpenRelationshipClass("sourceLayer", "destinationLayer"));
```

##### Attributed relationship classes

Any relationship class—whether simple or composite and of any particular cardinality—can have attributes. Relationship classes with attributes are stored in a table in the database. This table contains at least the foreign key to the origin feature class or table and the foreign key to the destination feature class or table.

An attributed relationship can also contain any other attribute. For example, if you consider an attributed relationship class that relates a feature class that stores water laterals and a feature class that stores hydrants, water lateral objects have their own attributes, and hydrant objects have their own attributes. The relationship class describes which water laterals feed which hydrants. Because you want to store some kind of information about that relationship—such as the type of riser connecting the two—you can store this information as attributes in the relationship class.

In the ArcGIS.Core.Data API, the [AttributedRelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6861.html) class inherits from RelationshipClass. All [RelationshipClasses] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7565.html) that have an intermediate table are treated as attributed relationship classes, regardless of whether or not user-defined attributes exist. 

The [ArcGIS.Core.Data.AttributedRelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6861.html) object can only be obtained from the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object.

```C#
ArcGIS.Core.Data.AttributedRelationshipClass attrRelationshipClass = geodatabase.OpenDataset<ArcGIS.Core.Data.AttributedRelationshipClass>("AttrRelClassName");
```
For more information on working with relationship classes, see [Working with relationship classes] (#working-with-relationship-classes).

###### Attributed relationship classes in a feature service

Attributed relationship classes have a corresponding table backing them, and the tables have IDs associated with them. Thus, to open attributed relationship classes, the OpenDataset<AttributedRelationshipClass> method is used with the integer ID or string representation of the ID for the backing table.

```C#
ArcGIS.Core.Data.AttributedRelationshipClass attributedRelationshipClass = featureService.OpenDataset<AttributedRelationshipClass>(4));
ArcGIS.Core.Data.AttributedRelationshipClass attributedRelationshipClassForAlias = featureService.OpenDataset<AttributedRelationshipClass>("attributedRelationshipAlias"));
```

#### Definitions

[Definition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6975.html) is a concept that represents the metadata about the dataset. While the dataset provides a way to access the data that it encapsulates, the definition describes the dataset's schema, unique properties associated with it, and so on.

It should be noted that all the classes that inherit from the [ArcGIS.Core.Data.Dataset] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6958.html) abstract class have methods, which are unique behaviors expected from that dataset. However, all the metadata must be accessed via the Definition abstract class.

One of the reasons for separating the metadata into a Definition is that opening a [Definition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6975.html) is a lightweight operation when compared to opening a dataset. For example, if you only need information regarding Polyline FeatureClasses, getting and filtering definitions is more efficient than opening all the FeatureClasses to do the same.

The classes that inherit from the Definition abstract class are as follows:

* [TableDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7722.html)—Metadata for an ArcGIS.Core.Data.Table dataset. Some major objects accessible from TableDefinition are Fields, Subtypes, Indexes, names of the ObjectIDField, SubtypeField, GlobalIDField, and so on.
* [FeatureClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7018.html)—Inherits from TableDefinition and has additional access to metadata specific to FeatureClasses, especially methods to access ShapeField, ShapeType, SpatialReference, Area, Length, and so on.
* [FeatureDatasetDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7041.html)—Metadata that provides access to the SpatialReference and Extent of the FeatureDataset.
* [RelationshipClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7576.html)—Metadata for an ArcGIS.Core.Data.RelationshipClass providing access to information such as the cardinality, origin and destination datasets, Origin Foreign Key field, if it's composite, and if it represents the RelationshipClass relating the dataset and its Attachment Table.
* [AttributedRelationshipClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6875.html)—Inherits from RelationshipClassDefinition and provides additional access to the Destination Foreign Key field,  fields representing the Attribute column names, and so on.
* [UnknownDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7751.html)—Represents an attempt to access a definition of a dataset that is not yet supported by the API. This includes geometric networks, cadastral fabrics, and topologies.

The two options for accessing [Definitions] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6975.html) are as follows:

* Opening a [Definition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6975.html) from a [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html)—Typically this is used when it is not anticipated that the dataset will be opened.

```C#
ArcGIS.Core.Data.FeatureDatasetDefinition definition = geodatabase.GetDefinition<FeatureDatasetDefinition>("FeatureDatasetName");
```

* Opening the [Definition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6975.html) from the dataset—This is used when the dataset is already open and the reference is accessible.

```C#
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
    using (ArcGIS.Core.Data.Table table = (selectedLayer as FeatureLayer).GetTable())
    {
        ArcGIS.Core.Data.TableDefinition definition = table.GetDefinition();
    }
}
```


#### Fields

Tables, feature classes, and attributed relationship classes are composed of fields, which are synonymous with columns. The fields represent the schema of the corresponding dataset.

In ArcGIS.Core.Data, the fields are always returned as a read-only list of [ArcGIS.Core.Data.Field] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7066.html) objects accessible by calling GetFields() on the following objects:

* [TableDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7722.html)
* [FeatureClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7018.html)
* [AttributedRelationshipClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6861.html)
* [RowCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7621.html)
* [RowBuffer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7611.html)
* [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html)
* [Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html)
* [AttributedRelationship] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6849.html)

For the same dataset, the collection of fields obtained at the same time from the following sets of objects should be equivalent:

* TableDefinition, RowCursor, RowBuffer, and Row
* FeatureClassDefinition, RowCursor, RowBuffer, and Feature
* AttributedRelationshipClassDefinition and AttributedRelationship

After obtaining the read-only collection, you can use [LINQ] (https://msdn.microsoft.com/en-us/library/bb397926.aspx) to filter the list as shown below:

```C#
using (ArcGIS.Core.Data.Geodatabase geodatabase = new Geodatabase("path\\to\\gdb"))
using (ArcGIS.Core.Data.FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.FacilitySite"))
{
  ArcGIS.Core.Data.FeatureClassDefinition facilitySiteDefinition = enterpriseFeatureClass.GetDefinition();
  IReadOnlyList<ArcGIS.Core.Data.Field> fields = facilitySiteDefinition.GetFields();

  IEnumerable<ArcGIS.Core.Data.Field> dateFields = fields.Where(field => field.FieldType == FieldType.Date);
}
```

#### Domains

In a geodatabase, you can use rules to enforce different types of constraints on the tables and feature classes. The rules include attribute and relationship rules. Attribute rules are the most common, and they're created using domains. Domains are used to specify permissible values that can be assigned to a field. 

The following are the different types of domains in a geodatabase:
* Coded value—Specifies a list of valid values, each with a string representation.
* Range domains—Specifies a range of valid values through minimum and maximum numeric values.

In the ArcGIS.Core.Data API, a [Domain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6990.html) is a first class entity modeled as an abstract class. There are two classes, [RangeDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7551.html) and [CodedValueDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6886.html), that inherit from the [Domain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6990.html) abstract class. The [Domain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6990.html) provides access to the Name, FieldType, and Description of the [Domain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6990.html). [RangeDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7551.html) provides additional access to the Min and Max values. The [CodedValueDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6886.html) provides access to the code-value pairs returned as a C# Generic Sorted List of &lt;object,string&gt; where the key is the code.

Currently, Domains can only be accessed on the [Field] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7066.html) object [GetDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7072.html) method. It returns a Domain reference, which has to be safely cast based on the underlying [Domain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6990.html) type: [CodedValueDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6886.html) or [RangeDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7551.html). The [GetDomain] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7072.html) method has an optional Subtype parameter. This can be used to obtain the domain assigned for the field corresponding to that subtype value represented by the Subtype object passed in as the argument. If there is no domain assigned for the specified subtype, a null value is returned. If there is no subtype passed in, the domain returned is the default domain for the field. If no domain is assigned to a field, a null value is returned.

In future releases, the ability to get all the Domains at the Geodatabase level may be added.


```C#
using (ArcGIS.Core.Data.Geodatabase geodatabase = new Geodatabase("path\\to\\gdb"))
using (ArcGIS.Core.Data.FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.FacilitySite"))
{
  ArcGIS.Core.Data.FeatureClassDefinition facilitySiteDefinition = enterpriseFeatureClass.GetDefinition();
  IReadOnlyList<ArcGIS.Core.Data.Field> fields = facilitySiteDefinition.GetFields();

  ArcGIS.Core.Data.Field doubleField = fields.First(field => field.FieldType == FieldType.Double);

  Domain domain = doubleField.GetDomain();

  if (domain is RangeDomain)
  {
    var rangeDomain = domain as RangeDomain;
    //The reason we can directly call convert to double because the domain was obtained from a double Field
    double minValue = Convert.ToDouble(rangeDomain.GetMinValue());
    double maxValue = Convert.ToDouble(rangeDomain.GetMaxValue());
  }

  if (domain is CodedValueDomain)
  {
    var codedValueDomain = domain as CodedValueDomain;
    SortedList<object, string> codedValuePairs = codedValueDomain.GetCodedValuePairs();
    IEnumerable<KeyValuePair<object, string>> filteredPairs = codedValuePairs.Where(pair => Convert.ToDouble(pair.Key) > 20.0d);
    double code = Convert.ToDouble(codedValueDomain.GetCodedValue("sampleValue"));
    string value = codedValueDomain.GetName(21.45d);
  }
}
```

#### Subtypes

[Subtypes] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7695.html) are a way to partition objects in a single table into groups with similar rules and behavior. Although subtypes share a common set of fields, each group can have its own attribute and relationship rules, as well as different default values at creation time. An example of this is parcels of land that are often divided into residential, commercial, and industrial subtypes. Subtypes are defined for a single table or feature class and cannot be shared.

Subtypes for the table or feature class can be obtained via [TableDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7722.html) and [FeatureClassDefinition] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7018.html). Using the [GetSubtypes] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7740.html) method returns a read-only list of [subtype] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7695.html) objects. Each [subtype] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7695.html) object provides access to the subtype code and the subtype name.

```C#
using (ArcGIS.Core.Data.Geodatabase geodatabase = new Geodatabase("path\\to\\gdb"))
using (ArcGIS.Core.Data.FeatureClass enterpriseFeatureClass = geodatabase.OpenDataset<FeatureClass>("Fittings"))
{
  var featureClassDefinition = enterpriseFeatureClass.GetDefinition();
  var bendSubtype = featureClassDefinition.GetSubtypes().First(subtype => subtype.GetName().Equals("BEND"));
  var sleeveSubtype = featureClassDefinition.GetSubtypes().First(subtype => subtype.GetName().Equals("SLEEVE"));

  var typeCodeDescFieldIndex = featureClassDefinition.FindField("TYPE_CODE_DESC");
  ArcGIS.Core.Data.Domain domainForBend = featureClassDefinition.GetFields()[typeCodeDescFieldIndex].GetDomain(bendSubtype);
  string bendDomainName = domainForBend.GetName();
  ArcGIS.Core.Data.Domain domainForSleeve = featureClassDefinition.GetFields()[typeCodeDescFieldIndex].GetDomain(sleeveSubtype);
  string sleeveDomainName = domainForSleeve.GetName();
  ArcGIS.Core.Data.Domain domainForNoSubtype = featureClassDefinition.GetFields()[typeCodeDescFieldIndex].GetDomain();
  string masterDomainName = domainForNoSubtype.GetName();
}
```

#### Querying data

The following are the two ways to query data using this API:

* Selection—Access either the entire list of object IDs or the list object IDs for [rows] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html)/[features] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html) matching a criteria. Selection is typically used for obtaining object IDs that satisfy a criteria so that you can, for example, highlight the features on the map. The advantage of using selection is that it's a lightweight operation compared to getting the entire row. Selection is also helpful for combining multiple disparate selections from the same Table/FeatureClass into a single selection.
* Search—Used to access not only the object ID, but also values for all or a subset of fields on the Table/FeatureClass. Search is also required when any editing of data has to be performed.

##### QueryFilter

A query filter is used to restrict the records retrieved from the database during a query (with the QueryFilter.WhereClause property), specify which fields of the query result are populated (with the QueryFilter.SubFields property), order the returned result in a certain order (with the QueryFilter.PostfixClause property), and possibly get only unique/distinct results (using the QueryFilter.PrefixClause property).
Query filters are used to create cursors and selections and are common throughout the Geodatabase API.

[ArcGIS.Core.Data.QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) represents the class for creating a query filter. It is one of the very few objects in the ArcGIS.Core.Data API that is thread-agnostic (that is, you can create a [QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) on a non-MCT thread).

```C#
QueryFilter queryFilter = new QueryFilter();

string whereClause = "OWNER_NAME = 'ADA IAN'";
queryFilter.WhereClause = whereClause;

string prefixClause = "DISTINCT";
queryFilter.PrefixClause = prefixClause;

string postfixClause = "ORDER BY OWNER_NAME";
queryFilter.PostfixClause = postfixClause;

string subFields = "OBJECTID, OWNER_NAME";
queryFilter.SubFields = subFields;
```

[ArcGIS.Core.Data.SpatialQueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7679.html) inherits from [ArcGIS.Core.Data.QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) and has additional properties to specify the filter geometry and spatial relationship type (using the [ArcGIS.Core.Data.SpatialRelationship] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6828.html) enum) to use for the filter geometry to filter the results.

```C#
MapPoint minPoint = new MapPointBuilder(-123, 41).ToGeometry();
MapPoint maxPoint = new MapPointBuilder(-121, 43).ToGeometry();
SpatialQueryFilter spatialFilter = new SpatialQueryFilter
{
  WhereClause = "OWNER_NAME = 'ADA IAN'",
  FilterGeometry = new EnvelopeBuilder(minPoint, maxPoint).ToGeometry(),
  SpatialRelationship = SpatialRelationship.Intersects,
};
```

###### Where clause

A Where clause is a component of a Structured Query Language (SQL) statement that defines attribute constraints on a query. Where clauses are used as properties by QueryFilter and SpatialQueryFilter. Where clauses can consist of one-to-many expressions, linked by logical connectors (AND and OR). The following is the valid format for a Where clause expression:

operand1 predicate operand2

Operands can consist of a field name from a table, a numeric constant, a character string, a simple arithmetic expression, a function call, or a subquery.

| Predicate | Meaning | Example |
| ---| --- | --- |
| = | Is equal to | TYPE = 3 |
| <> | Is not equal to | PROVINCE <> 'NS' |
| >= | Is greater than or equal to | POPULATION >= 10000 |
| <= | Is less than or equal to | AVG_TEMP <= 25 |
| > | Is greater than | HEIGHT > 10 |
| < | Is less than | SPD_LIMIT < 65 |
| [NOT] BETWEEN | Is between a minimum and maximum value | DIAMETER BETWEEN 5 AND 10 |
| [NOT] IN | Is in a list or the results of a subquery | TYPE IN ('City', 'Town') |
| [NOT] EXISTS | Checks a subquery for results | EXISTS (SELECT * FROM PARCELS WHERE TYPE='RES') |
| [NOT] LIKE | Matches a string pattern | CITY_NAME LIKE 'Montr_al' |
| IS [NOT] NULL | Is value NULL | WEBSITE IS NULL |

The following are the two types of wildcards that can be used with the LIKE predicate: 
* Single-character wildcard (underscore, _)
* Multiple-character wildcard (percent sign, %)

Strings containing single-character wildcards evaluate to true if the wildcard corresponds to a single character in the comparison string, whereas strings containing multiple-character wildcards evaluate to true if the wildcard corresponds with zero-to-many characters in the comparison string. 

The following are example statements:
* 'Belmont' LIKE '%mont' (evaluates to true)
* 'Belmont' LIKE '%elmont%' (evaluates to true)
* 'Belmont' LIKE 'Belmont_' (evaluates to false)
* 'Belmont' LIKE 'Bel_ont' (evaluates to true)

###### Selection

In the ArcGIS.Core.Data API, to obtain a [Selection] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7630.html), the Select method must be called on the Table/FeatureClass or on a Selection object. The Select method takes the following two parameters:

* QueryFilter—Can be either an [ArcGIS.Core.Data.QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) for Table/FeatureClass or an [ArcGIS.Core.Data.SpatialQueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7679.html) for FeatureClass. The default value is null, which means that the [Selection] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7630.html) will not filter any object IDs. 
* [SelectionOption] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6825.html)—Takes an enum value that can be SelectionOption.Normal, SelectionOption.None, or SelectionOption.OnlyOne. This is a default parameter with a default value of SelectionOption.Normal.
  * SelectionOption.Normal—Gives all the records that match the filter.
  * SelectionOption.OnlyOne—Gives the first record matching the filter.
  * SelectionOption.None—Gives an empty selection. This is intended to be used for combining multiple selections.

```C#
using (Geodatabase geodatabase = new Geodatabase("path\\to\\sde\\file\\sdefile.sde"))
using (Table enterpriseTable = geodatabase.OpenDataset<Table>("LocalGovernment.GDB.piCIPCost"))
{
  QueryFilter anotherQueryFilter = new QueryFilter { WhereClause = "FLOOR = 1 AND WING = 'E'" };

  // For Selecting all matching entries. SelectionOption.Normal is the default parameter.
  Selection anotherSelection = enterpriseTable.Select(anotherQueryFilter);

  // This can be used to get one record that matches the criteria. No assumptions can be made about which record satisfying the criteria is selected.
  Selection onlyOneSelection = enterpriseTable.Select(anotherQueryFilter, SelectionOption.OnlyOne);

  // This will always be one.
  int singleRecordCount = onlyOneSelection.GetCount();

  // This will always have one record.
  IReadOnlyList<long> listWithOneValue = onlyOneSelection.GetObjectIDs();

  // This can be used to obtain an empty selection, which can be used as a container to combine results from different selections.
  Selection emptySelection = enterpriseTable.Select(anotherQueryFilter, SelectionOption.Empty);
}
```

###### Search

Searching a Table or FeatureClass is necessary for reading and modifying the data in rows matching the query specified by [ArcGIS.Core.Data.QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) or [ArcGIS.Core.Data.SpatialQueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7679.html).

The result of the search is an [ArcGIS.Core.Data.RowCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7621.html), which has an interface similar to the System.Collections.IEnumerator interface (with the exception of the Reset method). [RowCursor.MoveNext()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) returns a Boolean representing whether the last record in the result has been returned. If the result is empty, the first call to [RowCursor.MoveNext()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) will return false. Typically, to access all the rows in [RowCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7621.html), MoveNext is used in conjunction with a while loop. If [RowCursor.MoveNext()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) is true, [RowCursor.Current] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7629.html) gives the [ArcGIS.Core.Data.Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) reference. The underlying object is [ArcGIS.Core.Data.Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) or [ArcGIS.Core.Data.Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html) for a [Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) or a [FeatureClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html) respectively. If the object is really a Feature object, it can be cast to a Feature to access the Shape.

To Search a [Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) or [FeatureClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7008.html), you can use the [Search] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) method, which has the following two parameters: 

* [QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html)—Specifies the filter for fetching the rows matching the filter. The default value is null, and a null value fetches all the rows in the table.
* Boolean for Recycling—Specifies whether successive rows obtained from the row cursor will use a new memory location for each row or use the same memory location as MoveNext is called. [Recycling] (#recycling) is explained in more detail in later sections.

```C#
using (Geodatabase geodatabase = new Geodatabase("path\\to\\sde\\file\\sdefile.sde"))
using (FeatureClass schoolBoundaryFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
{
    // Using a spatial query filter to find all features that have a certain district name and lying within a given Polygon.
    SpatialQueryFilter spatialQueryFilter = new SpatialQueryFilter
    {
        WhereClause = "DISTRCTNAME = 'Indian Prairie School District 204'",
        FilterGeometry = new PolygonBuilder(new List<Coordinate>
                          {
                            new Coordinate(1021880, 1867396),
                            new Coordinate(1028223, 1870705),
                            new Coordinate(1031165, 1866844)
                          }).ToGeometry(),

        SpatialRelationship = SpatialRelationship.Within
    };

    //Without Recycling
    using (RowCursor indianPrairieCursor = schoolBoundaryFeatureClass.Search(spatialQueryFilter, false))
    {
        while (indianPrairieCursor.MoveNext())
        {
            using (Feature feature = (Feature)indianPrairieCursor.Current)
            {
                int nameFieldIndex = spatialSearch.FindField("NAME");
                string districtName = Convert.ToString(feature["DISTRCTNAME"]);
                double area = Convert.ToDouble(feature["SCHOOLAREA"]);
                string name = Convert.ToString(feature[nameFieldIndex]);
                Geometry geometry = feature.GetShape();
            }
        }
    }
}
```

###### Working with rows and features

[ArcGIS.Core.Data.Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html) inherits from [ArcGIS.Core.Data.Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) and adds the methods for getting and setting the shape on the feature. 

On Row (and Feature), there is an [integer-based indexer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7609.html) and a [string-based indexer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7610.html) for accessing the attributes of the row. If the index of the field is known, the [integer-based indexer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7609.html) is used, and the [string-based indexer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7610.html) is used when the field name is known. The return value is always System.Object and must be cast into the corresponding type based on the field type inferred from the corresponding [Field] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7066.html) object.

To work with geometries, [GetShape()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7004.html) and [SetShape(Geometry)] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7006.html) must be used. Something to keep in mind while modifying shapes is that since [Geometry] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8158.html) is an [immutable] (ProConcepts-Geometry#immutable-geometries) object, when you set the Shape to a new geometry, the corresponding Builder needs to be used to [build a new geometry] (ProConcepts-Geometry#building-geometries) (possibly using the existing geometry obtained from Feature.GetShape()).

###### Recycling

Recycling can be used for better performance while accessing complex and large datasets and is typically used to render the shapes on the map or populate a table in the UI. 

To enable recycling, the second parameter to the [Search] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) is set to true (which is the default parameter value). When using recycling, for successive [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) references obtained while calling [MoveNext] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) on the [RowCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7621.html), all references obtained in previous iterations of [MoveNext] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) will point to the current [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) the [RowCursor.Current] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7629.html) is referring to. This means that once [MoveNext] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7628.html) is called, the previous row is no longer available. 

```C#
using (Geodatabase geodatabase = new Geodatabase("path\\to\\sde\\file\\sdefile.sde"))
using (FeatureClass schoolBoundaryFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
{
    QueryFilter queryFilter = new QueryFilter
    {
        WhereClause = "DISTRCTNAME = 'Indian Prairie School District 204'"
    };

    using (RowCursor indianPrairieCursor = schoolBoundaryFeatureClass.Search(queryFilter, true))
    {
      try
      {
        Row row1 = null;
        if(indianPrairieCursor.MoveNext())
          row1 = indianPrairieCursor.Current;
        Row row2 = null;
        if(indianPrairieCursor.MoveNext())
          row2 = indianPrairieCursor.Current;

        // If the code reaches this point,
        // row1 and row2 are referencing the second row object obtained 
        // when the MoveNext was called the second time
      }
      finally
      {
        if(row1 != null)
          row1.Dispose();
        if(row2 != null)
          row2.Dispose();
      }
    }
}
```

##### SQL Syntax

While crafting queries, creating new fields, or creating new tables that have to be executed against multiple platforms (such as file geodatabases, SQL Server enterprise geodatabases, Oracle enterprise geodatabases, shapefiles, and so on), there are subtle differences to be taken into consideration.

Some of these considerations are as follows:

* The specific function name for the current flavor of database against which the query is executing
* The correct qualification for the table name or column name
* The owner name for the given fully-qualified table name
* Whether string comparison is case sensitive
* The timestamp, date, or time format accepted or returned
* Whether the table or field name can start with a certain character or contain a certain character
* Whether a given word is considered as a keyword for the database
* What SQL clauses or predicates can be used in the query

These considerations are necessary to be able to develop applications that can work with multiple data platforms.

The [SQLSyntax] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14328.html) class, obtained from the [Datastore] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html), provides the capability to answer these questions and write code that will be successful in its execution. See [Using SQLSyntax to form platform agnostic queries] (ProSnippets-Geodatabase#using-sqlsyntax-to-form-platform-agnostic-queries) for an example.

##### Joins

Joins are used to combine fields from two tables into a single table representation. The tables that participate in a Join can be from the same or different datastores. Joins are created from relationship classes. The relationship class can be from a geodatabase or be defined in memory as a virtual relationship class. The virtual relationship class (also used for Relate) is an important concept as it is by this means that a Join can join tables from different datastores. A few examples would be an enterprise feature class joined with a query layer or a feature class in an shapeFile with a feature class in a file geodatabase. The capability of Joins to be performed across datastores separates them from QueryDefs. Joins do not support one-to-many cardinality. Joins are read-only; however, they reflect data changes that are made to the base tables. Creating a Join requires two tables (or feature classes) and a relationship class.

To obtain a [Join] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14520.html) in ArcGIS.Core.Data API, the first step is to obtain the relationship class. This can be a RelationshipClass that is opened from the geodatabase, or you can create an in-memory RelationshipClass using the [VirtualRelationshipClassDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14586.html).

To create a [VirtualRelationshipClassDescription] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic14586.html), you need the left and right tables from the FeatureLayer, the project item using the [DataFactory] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8935.html), or a Datastore.

For example,
```C#
ArcGIS.Desktop.Mapping.Layer selectedLayer = MapView.Active.GetSelectedLayers()[0];
if (selectedLayer is ArcGIS.Desktop.Mapping.FeatureLayer)
{
  using (Geodatabase geodatabase = new Geodatabase("path\\to\\sde\\file\\sdefile.sde"))
  using (FeatureClass leftFeatureClass = geodatabase.OpenDataset<FeatureClass>("LocalGovernment.GDB.SchoolBoundary"))
  using (Table rightTable = (selectedLayer as FeatureLayer).GetTable())
  {
    Field originPrimaryKey = leftFeatureClass.GetDefinition().GetFields().FirstOrDefault(field => field.Name.Equals("primaryKeyField"));
	Field destinationForeignKey = leftFeatureClass.GetDefinition().GetFields().FirstOrDefault(field => field.Name.Equals("foreignKeyField"));
	VirtualRelationshipClassDescription relationshipClassDescription = new VirtualRelationshipClassDescription(originPrimaryKey, destinationForeignKey, RelationshipCardinality.OneToMany);
	RelationshipClass relationshipClass = leftFeatureClass.RelateTo(rightTable, relationshipClassDescription);
  }
}
```

Once you have a relationship class, use the JoinDescription to specify the attributes of the Join such as the following:
* RelationshipClass: This is a mandatory argument for the join.
* JoinType: Whether the join is an inner join or a left outer join.
* JoinDirection: Whether the join goes from the left table to the right table (Forward) or right table to the left table (Backward).
* TargetFields: The fields from the left table that must be included. (Note that if the Join is Backward, the target fields are from the right table.)
* QueryFilter: To filter the contents of the Join based on a query.
* Selection: The selection to be used in creating the join.

```C#
JoinDescription joinDescription = new JoinDescription(relationshipClass)
{
  JoinType = JoinType.LeftOuterJoin,
  JoinDirection = JoinDirection.Backward
};
using (Join join = new Join(joinDescription))
using (Table joinedTable = join.GetJoinedTable())
{
  //The joinedTable is an ArcGIS.Core.Data.Table reference that can be either an ArcGIS.Core.Data.Table or an ArcGIS.Core.Data.FeatureClass (depending upon whether the join has a Shape column)
}
```

Some things to keep in mind about Joins:
* Definitions are not supported on Joins since they are temporary in nature.
* Selections on the Table obtained from the join are based on distinct values in the unique identifier column. So, if you have a Join using a relationship class that is a one-to-many relationship class and the same row on the left table matches multiple rows on the right table, the selection will return only one of the matches, but the search will return all of them.
* Every attempt will be made to perform the join on the server side (executing the sql query, which would include the join to return the results) to improve performance. In some cases, this might not be possible (for example, when the left and right tables are from different datastores), and the join will be performed on the client side.

##### When to use different query constructs

There are many different constructs for querying data such as [searching a table or featureclass] (#search), [QueryDefs] (#querydef), [QueryTables] (#querytable), [Query Layers] (#query-layers), and [Joins] (#joins). The following shows the advantages of certain constructs in specific scenarios:

* A simple query involving a single registered table in a geodatabase: Table.Search or FeatureClass.Search is the best suited for this purpose.
* A one-off query with a join within a geodatabase to obtain the data: QueryDef is the best suited since it returns a row cursor with the data matching the query.
* Using the same query joining two or more tables within the geodatabase multiple times: QueryTable may be better suited, since there can be performance advantages of doing so, compared to executing the QueryDef evaluation multiple times.
* Adding the result of a query involving a single table within a geodatabase to the map or using the result in a geoprocessing tool: QueryTable is the best suited construct for this purpose. In addition, QueryTable would also work with versioned data (when using a descendant version) or archived data (when using a historical moment).
* Adding the result of a query joining two or more tables within a geodatabase to the map or using the result in a geoprocessing tool: In this case, either a QueryTable or a Join is suitable, since both contructs allow recursive joins (creating a join from a joined table or creating a querytable from a querytable), and they work with versioned and archived data.
* Executing a simple query or a join within a database (without a geodatabase schema): Query Layer is the best suited construct.
* Executing a join that spans across multiple datastores (such as a file geodatabase and a sql server database): Join is the only construct that allows joining data from multiple datastores.

#### Versioning

Versioning allows multiple users to edit spatial and tabular data simultaneously in a long transactional environment. Users can directly modify the database without having to extract data or lock features in advance.

The following are the three primary abilities that are provided by the API:

* Lists all the versions in a geodatabase, including properties of the versions
* Connects a specific version
* Lists the differences between Tables and FeatureClasses from different versions

The [VersionManager] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7772.html) object can be accessed from the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object. [VersionManager] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7772.html) provides access to the currently connected version; a list of historical versions; and a list of all public versions, protected versions, and private versions owned by the currently connected user. It should also be noted that [VersionManager] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7772.html) is only accessible if the [IsVersioningSupported] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7102.html) method on the [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object returns true.

The versions returned are [ArcGIS.Core.Data.Version] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7757.html) objects, which provide access to the following:

* Attributes such as name, access type, and description
* Parent Version object 
* List of child Version objects
* Whether the current user is the owner of the version

To connect to a version represented by a [Version] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7757.html) object obtained from [VersionManager] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7772.html), you can call the [Connect] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7762.html) method on the [Version] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7757.html) object, which returns the corresponding [Geodatabase] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7085.html) object so that datasets in that version of the geodatabase can be obtained.

To find differences, one workflow could be as follows:

1. Get the Geodatabase object using one of the methods described in [Geodatabase] (#geodatabase).
2. Use [VersionManager] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7772.html) to find the other Version object of interest.
3. Get the Geodatabase object for the other version using [Connect()] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7762.html).
4. Open the corresponding Table/FeatureClasses from both Geodatabase objects.
5. Get the [DifferenceCursor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6982.html) using the Differences method.

The type of difference can be specified as a parameter to the [Differences] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7712.html) method using the [ArcGIS.Core.Data.DifferenceType] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6818.html) enum.

```C#
using (ArcGIS.Core.Data.Geodatabase geodatabase = new Geodatabase("path\\to\\sde\\file"))
{
  VersionManager versionManager = geodatabase.GetVersionManager();
  var versionList = versionManager.GetVersions();

  //The default version will have a null Parent
  Version defaultVersion = versionList.First(version => version.GetParent() == null);
  
  IEnumerable<Version> publicVersions = versionList.Where(version => version.GetAccessType() == VersionAccessType.Public);
  Version qaVersion = defaultVersion.GetChildren().First(version => version.GetName().Contains("QA"));

  Geodatabase qaVersionGeodatabase = qaVersion.Connect();

  var currentFeatureClass = geodatabase.OpenDataset<FeatureClass>("featureClassName");
  var qaFeatureClass = qaVersionGeodatabase.OpenDataset<FeatureClass>("featureClassName");

  DifferenceCursor differenceCursor = currentFeatureClass.Differences(qaFeatureClass, DifferenceType.DeleteNoChange);
  
  while (differenceCursor.MoveNext())
  {
    //The current row value refers to the row on the source Table/FeatureClass
    //Thus, for DeleteNoChange differences, the row will be null
    Row current = differenceCursor.Current;
    long objectID = differenceCursor.ObjectID;
    //Do something with the object Id
  }
}
```

<!--#### Archiving-->

#### Working with relationship classes

The following operations can be performed on [RelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7565.html):

* Create a relationship—To create a relationship, you need to pass in the references to the origin class row and the destination class row to the [CreateRelationship] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7570.html) method on the [RelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7565.html) object. Keep in mind that the Origin Class Primary Key value (and the Destination Class Primary Key value for attributed relationship classes) must be set for [CreateRelationship] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7570.html) to function as expected. See [Creating a Relationship] (ProSnippets-Geodatabase#creating-a-relationship) for an example. For attributed relationship classes, the attributes can be added by passing in a RowBuffer as the third argument (which is an optional parameter). The [RowBuffer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7611.html) can be obtained by calling [CreateRowBuffer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6869.html) on the [AttributedRelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6861.html) object.

* Delete a relationship—Similar to creating a relationship, when deleting a relationship, the references to the origin row and the destination row must be passed into the [DeleteRelationship] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7571.html) method on [RelationshipClass] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7565.html). See [Deleting a Relationship] (ProSnippets-Geodatabase#deleting-a-relationship) for an example.

* Find rows related by a given RelationshipClass—Given a list of objectids from the origin class or the destination class, [GetRowsRelatedToOriginRows] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7574.html) or [GetRowsRelatedToDestinationRows] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7573.html), respectively, give the corresponding [row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) objects that are related to the object ids passed in. See [Getting Rows related by RelationshipClass] (ProSnippets-Geodatabase#getting-rows-related-by-relationshipclass) for an example.

#### Attachments

Attachments allow you to add files to individual features and can be images, PDFs, text documents, or any other type of file. For example, if you have a feature representing a building, you could use attachments to add multiple photographs of the building taken from several angles, along with PDF files containing the building's deed and tax information.

To add attachments, you first need to enable attachments on the feature class or table. When you enable attachments, a new table is created to contain the attachment files, and a new relationship class is created to relate the features to the attached files.

Since ArcGIS.Core.Data API is a DML only API, one option to enable attachments programmatically is to use the [Geoprocessing API](ProConcepts-Geoprocessing).

```C#
var parameters = Geoprocessing.MakeValueArray("path\\to\\sde\\connection.sde\\FeatureClassName");
var gpResult = await Geoprocessing.ExecuteToolAsync("management.EnableAttachments", parameters);
```

Determining whether a table or feature class has attachments enabled can be done using the [IsAttachmentEnabled] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7714.html) property on the Table and FeatureClass objects.

##### Adding attachments

To add an attachment, a new attachment object can be created using the [Attachment constructor] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6835.html). The Name, ContentType, and Data can be obtained and set using the methods on the new attachment. Once all the information has been set, the [AddAttachment] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7595.html) method on the [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) can be called with the newly created [Attachment] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6830.html) object to add the attachment. An example of adding attachments can be found at [Adding attachments] (ProSnippets-Geodatabase#adding-attachments).

To set the data on the attachment, a memory stream must be created from the file on disk. One way of accomplishing this is described in [Obtaining a MemoryStream from a file] (ProSnippets-Geodatabase#obtaining-a-memory-stream-to-modify-or-create-attachment-data).

##### Accessing attachments

To get attachments, the [GetAttachments] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7599.html) method on the Row can be used. If there are no arguments passed in, all the attachments for that row are returned. If there is a list of attachment IDs passed in as the first argument, the attachments matching the IDs are returned. The second argument is a Boolean, which is used to specify whether or not the data of the attachment should be returned. For an example of accessing attachments, see [Updating attachments] (ProSnippets-Geodatabase#updating-attachments).

##### Updating attachments

After getting the attachments from the row or feature, the getters and setters on the attachments can be used to set the Name, Content Type, and Data. Then, the updated attachment objects can be used to call [UpdateAttachment] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7607.html) on the [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) or [Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html). For an example of accessing attachments, see [Updating attachments] (ProSnippets-Geodatabase#updating-attachments).

##### Deleting attachments

To delete an attachment, you need to get the attachment from the row first, and use [DeleteAttachments] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7597.html) on the [Row] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7590.html) or [Feature] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6998.html) by passing in a list of attachment IDs to be deleted. The return value is a dictionary of attachment IDs to the exception thrown when the deletion of the corresponding attachment failed. If the dictionary is empty, the requested attachments were deleted successfully. If no arguments are passed to [DeleteAttachments] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7422.html), all the attachments for that row are deleted. For an example of deleting attachments, see [Deleting attachments] (ProSnippets-Geodatabase#deleting-attachments).

#### Editing datastores

The ArcGIS.Core.Data API provides support for performing multiple edits as a single transaction (also known as long transactions). The following are the two modes under which editing in a transaction can be accomplished:

* Editing in addin mode
* Editing in standalone mode

##### Editing in add-in mode

This is the normal mode of performing edits in a transaction while authoring add-ins for ArcGIS Pro. The [EditOperation] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9482.html) class provides the support for editing in a transaction in ArcGIS Pro. For more details, see [Advanced Editing](ProConcepts-Editing#advanced-editing) in the ArcGIS Pro ProConcepts Editing documentation.

##### Editing in stand-alone mode

When the ArcGIS.Core API is used outside ArcGIS Pro (for example, in a console application) using the [ArcGIS.CoreHost] (proconcepts-CoreHost) API support, it is referred to as stand-alone mode. In this mode, when performing edits in a transaction, the [ArcGIS.Core.Data.Geodatabase.ApplyEdits] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7093.html) method should be used.

```C#
using (RowCursor rowCursor = featureClass.Search(new QueryFilter {WhereClause = "NAME = 'Kern'"}, false))
{
  if(!rowCursor.MoveNext())
    return;
  Feature firstFeature = null;
  Feature secondFeature = null;
  geodatabase.ApplyEdits(() =>
  {
    rowCursor.Current["NAME"] = "Kern-Another";
    rowCursor.Current.Store();
    RowBuffer rowBuffer = featureClass.CreateRowBuffer();
    rowBuffer[FileGDBPathsAndNames.CountyNameColumn] = "Santa Ana";
    rowBuffer[FileGDBPathsAndNames.StateNameColumn] = "California";
    firstFeature = featureClass.CreateRow(rowBuffer);
    rowBuffer.Dispose();
    rowBuffer = featureClass.CreateRowBuffer();
    rowBuffer[FileGDBPathsAndNames.CountyNameColumn] = "Irvine";
    rowBuffer[FileGDBPathsAndNames.StateNameColumn] = "California";
    secondFeature = featureClass.CreateRow(rowBuffer);
    rowBuffer.Dispose();
  });
  rowCursor.Current.Dispose();
}
```

As shown in the above example, the ApplyEdits method takes an Action delegate, which encapsulates all the edits that must be performed in a transaction. The transaction is commited only if there are no exceptions thrown during the execution of the Action delegate. If there is any unhandled exception thrown during the execution, all the edits made up to that point are rolled back, and the transaction is aborted.

The following are the differences between how [EditOperation.ExecuteAsync] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9521.html) and [Geodatabase.ApplyEdits] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7093.html) work:

* The ApplyEdits method can only be used to make edits within a single geodatabase, while the ExecuteAsync on the EditOperation allows interleaving edits to multiple geodatabases.
* Unlike ExecuteAsync, ApplyEdits does not support Undo/Redo functionality.
* While ExecuteAsync requires a SaveEdits or DiscardEdits call to close the edit session, ApplyEdits implicitly closes both the edit session and edit operation.
* ApplyEdits does not support updating the map.

It should be noted that ApplyEdits is intended for editing outside ArcGIS Pro. For all editing in an add-in, EditOperation should be used.

<!-- #### Topologies -->
<!-- #### Query Classes -->

#### MCT exclusions

As explained previously, all methods in the ArcGIS.Core.Data API must be invoked on the Main CIM Thread (MCT). However, some exclusions exist. [ArcGIS.Core.Data.SpatialQueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7679.html) and [ArcGIS.Core.Data.QueryFilter] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7540.html) can be constructed on any thread; however, [Search] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) and [Select] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7716.html) using the QueryFilter still have to be called on the MCT.

When in doubt, refer to the triple-slash document to determine whether the method can be invoked on any thread.

#### Known issues

When you obtain an [ArcGIS.Core.Data.Table] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7702.html) reference from [FeatureLayer] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11584.html), for datastores other than file geodatabases and enterprise geodatabases and for methods other than [Search] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) and [Select] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7716.html), there may be unexpected exceptions raised. In future releases, appropriate methods on the Table object for all the datastores will be supported.

The feature services API is not complete. Currently, the only operations supported are opening a feature service datastore, opening datasets in a feature service datastore, creating/deleting/updating attachments, and executing search and select on the feature classes and tables. GetSubtypes and Editing feature service tables and feature classes are not yet supported.
