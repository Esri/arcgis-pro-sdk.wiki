The editing functionality in ArcGIS Pro is delivered through the ArcGIS.Desktop.Editing assembly. This assembly provides the framework to create and maintain your geographic data.

ArcGIS.Desktop.Editing.dll
  
```
Language:      C# and Visual Basic
Subject:       Editing
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          7/15/2015
ArcGIS Pro:    1.1
Visual Studio: 2013
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic

 * [Editing in ArcGIS Pro](#editing-in-arcgis-pro)
 * [Editing controls](#editing-controls)
   * [Commands](#commands)
   * [Tools](#tools)
   * [Modules](#modules)
 * [Editing environment](#editing-environment)
   * [Layer editability](#layer-editability)
   * [Save and discard](#save-and-discard)
 * [Performing edits](#performing-edits)
   * [EditOperation](#editoperation)
     * [Types of edit operations](#types-of-edit-operations)
     * [Error scenarios](#error-scenarios)
     * [Aborting edit operations](#aborting-edit-operations)
     * [Refreshing the map](#refreshing-the-map)
     * [Exceptions](#exception-to-the-rule)
   * [Edit Session](#edit-session)
 * [Working with attributes](#working-with-attributes)
   * [Updating subtypes](#updating-subtypes)
 * [Feature templates](#feature-templates)
   * [Accessing feature templates](#accessing-feature-templates)
   * [Creating and modifying feature templates](#creating-and-modifying-feature-templates)
   * [Removing feature templates](#removing-feature-templates)
 * [Events](#events)
   * [Row events](#row-events)
 * [Snapping](#snapping)
  

## Editing in ArcGIS Pro ##
The editing assembly is the entry point for performing all edits in ArcGIS Pro. It provides coarse grained classes for making edits to layers in the map in addition to directly editing feature classes through the Geodatabase API. When developing editing customizations, you can incorporate concepts and functionality from other assemblies, notably [Geometry](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geometry) and [Geodatabase](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase).


## Editing controls
Deciding how your customization is exposed to the end user is usually the first decision you need to make. The application framework can be customized to add your own commands, tools, and modules. The type of customization to use is largely based on how the user will interact with it. The following sections provide an overview of the types of customizations.

### Commands ###
Commands are usually buttons or menu items on the UI. Their functions typically work with a selected set, a whole layer, or by manipulating the editing environment in some way. Commands do not interact with the display, so if you need to draw a sketch, select features, or define an area, you need to write a tool instead. The Save, Discard, and Delete controls on the Edit tab are examples of edit commands.

You can use the ArcGIS Pro Button template in Visual Studio to create an edit command.


### Tools ###
Tools allow you to interact with the display in some manner. Custom tools can be used to define areas, create a sketch, or select features for an edit operation.

#### Sketch tools ####
Sketch tools are used to create an edit sketch in the display. The returned geometry is then used for further edit operations such as creating new or editing existing features.

You can use the ArcGIS Pro Sketch Tool template in Visual Studio to create a sketch tool. For more information on Map and Sketch tools, see the [MapTool](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Map-Exploration#maptool) reference in ArcGIS Pro concepts. The editing community samples contain examples of sketch tools.

#### Construction tools ####
Construction tools—such as the Point, Line, Polygon, and Circle tools—are used to create features in the template environment. Construction tools are sketch tools that also define the type of edit template geometry they are associated with.

You can use the ArcGIS Pro Construction Tool template in Visual Studio to create a construction tool. Configure the categoryRefID tag in the config.daml file for your tool to set the type of geometry the tool will be associated with.

### Modules ###
Every add-in creates a module that you can add custom code to. In an editing context, this can be used to set up event listeners for editing or application events when the module loads, assuming AutoLoad is true in the module configuration. See the Events section in this topic for more information on working with events.

## Editing environment ##
### Layer editability ###
Edits can be attempted on all editable layers and stand-alone tables, determined by the CanEditData property on [BasicFeatureLayer](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10463.html), [StandAloneTable](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11159.html), and [IDisplayTable](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10364.html). This property is a combination of the editability of the data source (read/write) and the IsEditable property of those classes, which represents the check box state on the List by Editing view of the table of contents.

### Save and discard ###
Editing environment methods such as [SaveEditsAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8456.html), [DiscardEditsAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8449.html), [UndoEditAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8465.html), and [RedoEditAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8452.html) can be found on the [Project](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8440.html) class. 

## Performing edits ##
All edits are performed through the [EditOperation](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8721.html) class and its members. The basic pattern to perform an edit is to instantiate the class, provide a name (which appears on the undo stack), call a member with the required parameters, and execute the operation.

The following example creates a new feature using a referenced edit template and a geometry:

```C#
//Create a new feature using a template and a geometry
var op = new EditOperation();
op.Name = "Create my feature";
op.Create(myTemplate, myGeometry);
op.Execute();
```

The [Execute](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8758.html) methods return a Boolean indicating the success of the edit. If the edit fails, returning false, the [ErrorMessage](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8802.html) property is populated with an error description if known.

Edit operations can contain many edits with a single execute. For example, you could create three features in the same operation (by calling Create three times), manipulate their attributes, and call Execute, which would result in one item on the undo stack. If one of those edits fails, however, you'll only see the ErrorMessage for the first one that fails.

### EditOperation ###

The edit operation defines the transactional scope for multiple edits so that the edits can be performed as a single atomic operation whereby failure in performing any edit within the specified group of edits will cause all other edits in the group to fail to be performed as well.

There are two distinct patterns when performing edits with the edit operation: 
* Working with layers within maps—The preferred method for performing edits is to use the methods on the EditOperation class (e.g., Create, Delete, Modify, and so on).
* Working directly with feature classes and tables in the [datastore](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore)—Using the Callback method and working with [RowCursors](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#search).

The edits to be performed in the edit operation must be specified as an [Action&lt;T&gt;](https://msdn.microsoft.com/en-us/library/018hxwa8%28v=vs.110%29.aspx) (where T is [IEditContext](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8706.html)) to the [Callback](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8734.html) method on the EditOperation class. This method is commonly called when performing edits directly against the geodatabase, rather than map layers, when using row cursors. 

It should be noted that the edit operation is not executed when the Callback is set up. This should be thought of as an act of telling EditOperation what needs to be executed when the edit operation is executed. When EditOperation.ExecuteAsync (or EditOperation.Execute) is called, the edit operation will perform the edits specified in the Action delegate when the edit operation is executed in transactional scope.

The following example illustrates the execution of the transaction:

```C#
    ArcGIS.Core.Data.Dataset dataset1 = null; 
    ArcGIS.Core.Data.Dataset dataset2 = null;

        //dataset1 and dataset2 are set before MakeEdits is called

    public async Task MakeEdits()
    { 
      EditOperation editOperation = new EditOperation();
      editOperation.Callback(Edits, dataset1, dataset2); //Nothing happens at the transaction level when this executes
      await editOperation.ExecuteAsync();   //Transaction starts, Edits are executed, Transaction ends
    }

    private void Edits(EditOperation.IEditContext context)
    {
      //Edit1
      //Edit2
      //…..
    }
```

#### Types of edit operations ####

There are two types of edit operations that can be performed:

* Long edit operations
    Long edit operations provide two major capabilities:
    - Undo or redo an edit operation.
    - Save or discard all the edit operations that have been performed since the first long edit operation was performed.
  Typically, a long edit operation is used when it is not known in advance whether or not an edit operation will be saved. Since only file geodatabase datasets and versioned enterprise geodatabase datasets support an ability to undo or redo edits performed on these datasets, it is logical that only file geodatabase and enterprise datasets can be edited using long edit operations (with one [exception] (#exceptions-to-the-rule)). 

* Short edit operations 
  These are the edit operations that are not added to the undo/redo stack and cannot be discarded once the operation is complete. Moreover, once the execution of a short edit operation is completed, the edit session is closed automatically. The edit operation boundary and edit session boundary are the same in the case of a short edit operation (which is the scope of the EditOperation Callback). Since non-versioned enterprise geodatabase datasets do not support undo/redo, these datasets should only be edited in a short edit operation. In future releases, support for editing file geodatabase or versioned enterprise geodatabase datasets in a short edit operation may be provided.

The EditOperation class has an EditOperation.EditOperationType property, which is of enum type [EditOperationType](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8719.html) having possible values of both long and short. In the application, the editor works on layers and stand-alone tables in the project. These members inherently know their data source and version state. For most edits, the editor determines the type of transaction to use based on the data sources in the edit operation. If the EditOperation.EditOperationType is not set, there will be an attempt to infer the EditOperationType based on the type of dataset (file geodatabase or enterprise geodatabase) and the VersionRegistrationType (in the case of enterprise geodatabase datastores) passed into the Callback.

The EditOperationType inference is based on the following rules:

* If the dataset is either a file geodatabase dataset or a versioned enterprise geodatabase dataset, the EditOperationType will be inferred as long.
* If the dataset is a non-versioned enterprise geodatabase dataset, the EditOperationType will be inferred as short. Keep in mind that if there are existing edits for that datastore in the project, the EditOperation execution will fail. In future releases, intelligence may be added to infer that edit operations whose callbacks have non-versioned datasets passed into them should be executed in long (albeit non-undoable) EditOperations when there are existing edits in the project.
* If multiple datasets from the same datastore are passed into the callback, all of the datasets should be of the same VersionRegistrationType. Otherwise, the edit operation execution will fail. This is true whether or not the EditOperationType is inferred.
* If multiple datasets from different datastores are passed in, for each set of datasets belonging to a datastore, an internal edit operation and session will be started based on the rules previously discussed. However, for all practical purposes, all the edits will be considered as being part of a single edit operation whose type would be inferred as follows:
  - If all the datasets from multiple datastores were non-versioned, the edit operation would be inferred as a short edit operation.
  - If there was at least one dataset from a file geodatabase or a versioned dataset from an enterprise geodatabase and other datasets were non-versioned, the edit operation would be inferred as a short edit operation.

Though the EditOperationType can be inferred, the property is provided as a way to guard against unexpected behavior. For example, if you expected a certain edit to happen only on non-versioned tables, setting the EditOperationType to long provides a guard against a circumstance where the table being edited was inadvertently registered as versioned.

#### Error scenarios ####

An error will be thrown upon the following scenarios:
* Irrespective of existing edits for a datastore, an EditOperation that is marked as short and a file geodatabase or versioned enterprise geodatabase dataset is passed into the Callback on the EditOperation.
* Irrespective of existing edits for a datastore, an EditOperation that is marked as long and a non-versioned enterprise geodatabase dataset is passed into the callback on the EditOperation.
* Given that, for a datastore, there are edits that have not been saved or discarded, an EditOperation that is marked as short.

#### Aborting edit operations ####

Edit Operations can be aborted only if the Callback method is used to edit datasets from [datastores] (/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore). 

To abort an edit operation, use the [Abort] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8711.html) method on the EditOperation object. This causes the transaction to abort (i.e., all changes are rolled back, and the edit operation result will be false with the error message having the value specified when the abort was made). 

```C#
    ArcGIS.Core.Data.Dataset dataset1 = null; 
    ArcGIS.Core.Data.Dataset dataset2 = null;

    //dataset1 and dataset2 are set before MakeEdits is called
        
    public async Task MakeEdits()
    {
      EditOperation editOperation = new EditOperation();
      editOperation.Callback(Edits, dataset1, dataset2); //Nothing happens at the transaction level when this executes
      await editOperation.ExecuteAsync();   //Transaction starts, Edits are executed, Transaction ends
    }
 
    private void Edits(EditOperation.IEditContext context)
    {
      bool somethingBadHappened = false;
      
      //Edit1
      
      if ( somethingBadHappened )
        context.Abort("ErrorMessage");
      
      //Edit2
      //…..
    }
```

In the above code, the result will be false, and the ErrorMessage would be "ErrorMessage".

#### Refreshing the map ####

Refreshing the map (or the attributes table) is only needed when the Callback method is used to edit datasets from [datastores] (/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore).
 
To refresh the map to reflect changes made in the data, call the [IEditContext.Invalidate] (http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8714.html) method on the IEditContext parameter on the Action delegate passed into the callback. 

```C#
public MakeEdits()
{
   EditOperation editOperation = new EditOperation();
   editOperation.Callback(Edits(), dataset1, dataset2……);   //Nothing happens at the transaction level when this executes
   await editOperation.ExecuteAsync()   //  Transaction starts, Edits are executed, Transaction ends
}

private Action<EditOperation.IEditContext> Edits()
{
    return delegate(EditOperation.IEditContext context)
    {
      RowBuffer buffer = table.CreateRowBuffer();
      //Populate RowBuffer
      Row row = table.CreateRow(buffer);
      context.Invalidate(row); //Notifies the editor to redraw the feature/row
      …..
      RowCursor cursor = table.Search(queryfilter, false);
      if(cursor.MoveNext())
      {
        Row another = cursor.Current;
        context.Invalidate(another); //Invalidate has to be called before the row is modified and store is called
        //Edit row attributes
        another.Store();
        context.Invalidate(another);//Also has to be called after the store
      }
      if(cursor.MoveNext())
      {
        Row yetAnother = cursor.Current;
        context.Invalidate(another); //Invalidate has to be called before delete
        another.Delete();
      }
    };
 }
```
Note: If it is known that the edits being made are not going to affect the rendering of any layers, you could avoid calling it at all; or if you knew it would only affect color and not location, you could call it at the end of store.

There are also overloads for Dataset and Datastore to perform invalidate when there are lots of edits.

#### Exceptions####

* Although it's recommended that file geodatabase and versioned enterprise geodatabase datasets should be edited in long edit operations, in future releases, the ability to perform edits on file geodatabase and versioned enterprise geodatabase datasets in short edit operations may be added.
* Although it's recommended that, in a long edit operation, only file geodatabase and versioned enterprise geodatabase datasets be edited, and all the datasets being edited in the edit operation have to pass in as arguments to the callback, you could omit passing in a non-versioned dataset to the callback while actually editing that dataset in the edit operation. This will not fail, but undo or discard will not rollback the changes made to the non-versioned dataset.
* Currently, there are no events being raised for Relationship class edits. This also includes the foreign key of the destination being changed or deleted.


### Edit session ###

An edit session is a collection of sequential edit operations, where each edit operation is a collection of edits—creates, deletes and changes to datasets in a datastore—and this collection of edits is performed atomically.

In ArcGIS Pro, the edit session starts when the first edit operation is executed. The life of the edit session differs depending on the [EditOperationType] (#editoperationtype) of the edit operation that's executed first.

If there are no edits in the project, in the case of a long edit operation, when the operation is executed, the edit session starts on the underlying datastore containing that data, and the code specified in the operation is executed. All additional long edit operations are included in the edit session and once Save Edits (ArcGIS.Desktop.Core.Project.Current.SaveEditsAsync()) or Discard Edits (ArcGIS.Desktop.Core.Project.Current.DiscardEditsAsync()) is called on the project, the undo/redo stack is cleared and the edit session is closed. 

The ability to save or discard an edit session is accessible through the ArcGIS.Desktop.Core.Project.Current singleton ([Example](http://www.dofactory.com/net/singleton-design-pattern)) object, which is of type ArcGIS.Desktop.Core.Project.

For undoable edit sessions, the edit session stays active until either Project.Current.SaveEditsAsync or Project.Current.DiscardEditsAsync is called. Until then, long edit operations can be undone or redone. Once the session is saved or discarded, the undo stack is cleared of these operations.

With short edit operations, each edit operation is treated as an individual session. If the first edit operation is performed on non-versioned or non-undoable data, the edit proceeds and is committed on success. The edit will not be placed on the undo stack. Even though you can call Project.Current.SaveEditsAsync or Project.Current.DiscardEditsAsync, they are effectively no-ops. Thus, calling undo or redo will also be no-ops because the edit session will be completed at the end of each non-undoable edit operation. This is technically a short transaction, but since the edit is committed immediately, the editor can start a new transaction, long or short, with the next edit.

## Working with attributes ##
Attribute values for features can be accessed and updated with the [Inspector](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8892.html) class. The basic pattern for using the Inspector class is to instantiate the class, load a feature or set of features from the same layer into the inspector, and use the members to read or write attributes. If the attributes have been updated in the inspector, the edit can be performed through the [EditOperation.Modify](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8769.html) method and executed as required.

Finding features to read or update can be done in the following ways:
* [Map.GetSelection](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10877.html)—Returns the selected features in a map. This method can also be used on a [layer](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10467.html) or [stand-alone table](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11165.html).
* [MapView.GetFeatures](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10954.html)—Returns features that intersect a supplied geometry.
* Layers and tables can be searched with a [QueryFilter](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7013.html) providing more geometry options and attribute predicates.

Each of these methods returns either a dictionary of features (mapmembers and oids) or a rowcursor that can be iterated through and loaded into the [Inspector](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8892.html) as required. If you are updating features, you should also check if the layer is editable, using [BasicFeatureLayer.CanEditData](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10463.html), before updating.

The following example updates the geometry and an attribute value on a selected feature:

```C#
QueuedTask.Run(() =>
{
  //Get the geometry of the selected feature.
  var selectedFeatures = MapView.Active.Map.GetSelection();
  var insp = new Inspector();
  insp.Load(selectedFeatures.Keys.First(), selectedFeatures.Values.First());
  var selGeom = insp.Shape;

  //var extPolyline = some geometry operation.
  
  //Set the new geometry back on the feature
  insp.Shape = extPolyline;

  //Update an attribute value
  insp["RouteNumber"] = 42;

  //Create and execute the edit operation
  var op = new EditOperation();
  op.Name = "Extend";
  op.Modify(insp);
  op.Execute();
});
```

If you have a reference to a mapmember, you can also return an [Inspector](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8892.html) object using the Inspect method on the member, supplying a single feature(oid).

Attributes within the inspector can be referenced by either their index or field name as a string. Note that the shape field can be accessed directly with the [Shape](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8937.html) property.

### Updating subtypes ###
Subtype fields should be updated with the [Inspector.ChangeSubtype](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8905.html) method with the propagation parameter set to true to ensure domain values on other fields are given default values to match the new subtype value. The subtype field can be referenced by name as a string, if known, or via the [SubtypeAttribute](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8938.html) property on the inspector.

## Feature templates ##
Feature templates are a central concept in the editing environment in ArcGIS Pro. Creating features using the editor relies on the use of feature templates.

Map authors create and manage feature templates with the Manage Templates pane, accessed from the Templates button in the Manage Edits group on the Edit tab. The map author can modify the default attribute values and set the default construction tool used to create the new type of feature.

Every feature template is associated with a feature layer. When a layer is persisted, as a layer file or in a project, the feature templates are stored as part of the layer's definition.

### Accessing feature templates ###
The following example shows how to access feature templates and set the current template:
```C#
//Get selected layer in toc
var featLayer = MapView.Active.GetSelectedLayers().First() as FeatureLayer;

QueuedTask.Run(() =>
{
  //Get the selected template in create features pane
  var currTemplate = ArcGIS.Desktop.Editing.Templates.EditingTemplate.Current;

  //Get all templates for a layer 
  var layerTemplates = featLayer.GetTemplates();

  //Find a template on a layer by name
  var resTemplate = featLayer.GetTemplate("Residential");

  //Activate the default tool on a template and set the template as current
  resTemplate.ActivateDefaultToolAsync();
});
```

### Creating and modifying feature templates ###
Feature templates are automatically generated for editable layers when they are added to a map. Templates are not regenerated if the renderer changes, for example, changing from single symbol to unique value. New templates can be created  for a layer or copied and altered from an existing template. Creating and modifying templates is done through the CIM classes.

The following example creates a new template for a layer from an existing template:
```c#
//Get parcels layer
var featLayer = MapView.Active.Map.FindLayers("Parcels").First();

QueuedTask.Run(() =>
{
  //Find a template on a layer by name
  var resTemplate = featLayer.GetTemplate("Residential");

  //Get CIM layer definition
  var layerDef = featLayer.GetDefinition() as CIMFeatureLayer;
  //Get all templates on this layer
  var layerTemplates = layerDef.FeatureTemplates.ToList();
  //Copy template to new temporary one
  var resTempDef = resTemplate.GetDefinition() as CIMFeatureTemplate;
  //Could also create a new one here
  //var newTemplate = new CIMFeatureTemplate();

  //Set template values
  resTempDef.Name = "Residential copy";
  resTempDef.Description = "This is the description for the copied template";
  resTempDef.WriteTags(new[] { "Testertag" });
  resTempDef.DefaultValues = new Dictionary<string, object>();
  resTempDef.DefaultValues.Add("YEARBUILT", "1999");

  //Add the new template to the layer template list
  layerTemplates.Add(resTempDef);
  //Set the layer definition templates from the list
  layerDef.FeatureTemplates = layerTemplates.ToArray();
  //Finally set the layer definition
  featLayer.SetDefinition(layerDef);
});
```

### Removing feature templates ###
Templates can be removed from a layer by removing them from the list of templates on the layer definition. The layer definition is then set back on the layer.

The following example removes templates from a layer that matches a pattern:

```c#
QueuedTask.Run(() =>
{
  //Get parcels layer
  var featLayer = MapView.Active.Map.FindLayers("Parcels").First();
  //Get CIM layer definition
  var layerDef = featLayer.GetDefinition() as CIMFeatureLayer;
  //Get all templates on this layer
  var layerTemplates = layerDef.FeatureTemplates.ToList();

  //Remove templates matching a pattern
  layerTemplates.RemoveAll(t => t.Description.Contains("Commercial"));

  //Set the templates and layer definition back on the layer
  layerDef.FeatureTemplates = layerTemplates.ToArray();
  featLayer.SetDefinition(layerDef);
});
```

## Events ##
The editing assembly provides events to listen for changes to objects at row level and for the execution of an edit operation. The specific events in the ArcGIS.Desktop.Editing.Events namespace are as follows:
* [RowCreatedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9004.html)—Raised when a row is created (Table.CreateRow()/FeatureClass.CreateRow())
* [RowChangedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8988.html)—Raised when a row is modified (Row.Store()/Feature.Store())
* [RowDeletedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9011.html)—Raised when a row is deleted (Row.Delete()/Feature.Delete())
* [EditCompletedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic8959.html)—Raised when EditOperation execution is complete

The following example subscribes to all types of events and reads the eventargs:
```C#
protected void SetupEvents()
{
  QueuedTask.Run(() =>
  {
    var featLayer = MapView.Active.GetSelectedLayers().First() as FeatureLayer;
    var layerTable = featLayer.GetTable();

    //Subscribe to row events for a layer
    var rowCreateToken = RowCreatedEvent.Subscribe(onRowEvent, layerTable);
    var rowChangeToken = RowChangedEvent.Subscribe(onRowEvent, layerTable);
    var rowDeleteToken = RowDeletedEvent.Subscribe(onRowEvent, layerTable);
  });

  //Subscribe to editevents
  var editComplete = EditCompletedEvent.Subscribe(onEditComplete);
}

protected void onRowEvent(RowChangedEventArgs args)
{
  //Show the type of edit
  Console.WriteLine("RowEvent " + args.EditType.ToString());
}

protected Task onEditComplete(EditCompletedEventArgs args)
{
  //Show the count of features changed
  Console.WriteLine("Creates: " + args.Creates.Values.Sum(list => list.Count).ToString());
  Console.WriteLine("Modifies: " + args.Modifies.Values.Sum(list => list.Count).ToString());
  Console.WriteLine("Deletes: " + args.Deletes.Values.Sum(list => list.Count).ToString());
  return Task.FromResult(0);
}
```
In this example, if you select two features and delete them, you would see two RowDeletedEvents and one EditCompletedEvent. The row events are fired during the execution of the edit operation, whereas the editcompleted event is fired after the edit has been committed and completed. You can cancel the edit operation during the row events. In each event type, the eventargs object provides more information about the edit itself. In your customization, you can choose which event to subscribe to according to your needs.

You should subscribe to events in a logical context. For example, you could set up the events in a module without any controls so that the events would fire globally for any project and any edit. Alternatively, you could set them up for a particular custom tool or toggle them through a button. Events should be unsubscribed when no longer required (e.g., on tool deactivate or module uninitialize) depending on how they were established.


### Row events ###

In ArcGIS Pro, the row events are public, but the subscription is on a per-dataset basis.
To listen to RowCreatedEvent, RowChangedEvent, and RowDeletedEvent, you subscribe to a public event by calling the static Subscribe on the event and passing in the Table or FeatureClass. If there was an edit performed of a specific type on a specific table or feature class, an event would be raised, which would cause only the event handler that was passed into the Subscribe call with that table or feature class that was edited. For example, table1 and table2 are two tables on a geodatabase and Subscribe was called on the RowCreatedEvent with Method1 as the event handler with the ArcGIS.Core.Data.Table object corresponding to table1 as the table argument. When a row is created in table1, only then is Method1 executed. Creating rows in table2 will not invoke Method1 (unless a second Subscribe call is made with Method1 with the ArcGIS.Core.Data.Table object corresponding to table1 as the table argument).

```C#
  public void Subscribe()
  {
    await QueuedTask.Run(() =>
        {
          using (var countiesFeatureClass = geodatabase.OpenDataset<FeatureClass>("Counties"))
          {
            var changedToken = RowChangedEvent.Subscribe(CountiesChangedEventHandler, countiesFeatureClass);
          }
        });
  }
    private void CountiesChangedEventHandler(RowChangedEventArgs args)
    {
      var row = args.Row;

      //Keep in mind the modifications being performed also cause cascaded events to be generated
      //So, make sure you have an "exit" condition, which makes sure there isn't an infinite loop of cascaded
      //events causing either a Stack Overflow or the application to hang indefinitely. 
      //An example of an exit condition is maintaining a list of objectIds processed by this handler, adding to the 
      //list if the object id is seen the first time and escaping the handler if the objectid is seen again
      //Another example is shown below
      if (!Convert.ToString(row["STATE_NAME"]).Contains("_FIPS"))
      {
        row["STATE_NAME"] = String.Format("{0}_FIPS", row["STATE_NAME"]);
        row.Store();
      }
    }

```
Similar to EditOperation.Callback, CountiesChangedEventHandler serves as the delegate/callback to be called when the event is raised. When RowChangedEvent.Subscribe is executed, the callback specified is registered with the editor. It is only when the event is raised that the callback code will be executed.

An important point to be noted is that RowChangedEvent is raised immediately when Row.Store()/Feature.Store() is executed. This means that, while the edit operation is executing, when the execution reaches the point when Row.Store is called, the execution control will be transferred immediately to the event handlers registered with the editor for RowChangedEvent before the next statement in the edit operation is executed. Effectively, even the event handler code is being executed in the transactional scope, and all the changes made to the datastore in the handler will also be rolled back if the edit operation is aborted. The same is true for RowCreatedEvent and RowDeletedEvent.

You can also abort an edit operation from within the event handler. The parameter on Subscribe is of type EditEventArgs, which has a CancelEdit("errormessage") method. This is equivalent to calling Abort on the EditOperation. 

The following are a few things to keep in mind:

* Do not dispose of the row obtained from RowChangedEventArgs/RowCreatedEventArgs/RowDeletedEventArgs. The same row could be used for calling more than one event handler.
* The subscription must be performed on the MCT. In the previous example, the Subscribe call is wrapped in QueuedTask.Run, but the actual code of the event handler is not. This is because the event handler will always be invoked on the MCT.
* It is advisable to unsubscribe at an appropriate point in the code using the subscription token obtained when Subscribe is called. 


## Snapping ##
On the UI, you can toggle snapping, set the snap modes (point, edge, vertex, and so on) and tolerance through the snapping drop-down menu and options dialog box from the Snapping group on the Edit tab. Additionally, you can control what layers to snap to through the List by Snapping view in the contents pane. The snapping API reflects these UI options.

The following example enables snapping on the UI and sets some options:

```C#
//Using ArcGIS.Desktop.Mapping
//enable snapping
Snapping.IsEnabled = true;

//Enable a snap mode, others are not changed.
Snapping.SetSnapMode(SnapMode.Point,true);
      
//Set multiple snap modes exclusively. All others will be disabled.
Snapping.SetSnapModes(SnapMode.Edge, SnapMode.Point);
      
//Set snapping options via get/set options
var snapOptions = await Snapping.GetOptionsAsync(myMap);
snapOptions.SnapToSketchEnabled = true;
snapOptions.XYTolerance = 100;
await Snapping.SetOptionsAsync(myMap,snapOptions);
```

The following example sets snapping availability on a layer:
```C#
//Read snapping availability for a layer
var canSnap = myFeatureLayer.IsSnappable;

//Set snapping availability for a layer
var featLayerDef = myFeatureLayer.GetDefinition() as ArcGIS.Core.CIM.CIMGeoFeatureLayerBase;
featLayerDef.Snappable = true;
myFeatureLayer.SetDefinition(featLayerDef);
```

To use the snapping environment in your custom map or sketch tool, set the tool's [UseSnapping](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9207.html) property to true. The snapping environment can be changed at any time during the sketch as required.