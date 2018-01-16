The editing functionality in ArcGIS Pro is delivered through the ArcGIS.Desktop.Editing assembly. This assembly provides the framework to create and maintain your geographic data.

ArcGIS.Desktop.Editing.dll
  
```
Language:      C# and Visual Basic
Subject:       Editing
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/6/2017
ArcGIS Pro:    2.1
Visual Studio: 2015, 2017
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic

 * [Editing in ArcGIS Pro](#editing-in-arcgis-pro)
 * [Editing controls](#editing-controls)
   * [Commands](#commands)
   * [Tools](#tools)
   * [Modules](#modules)
 * [Performing Edits with EditOperation](#performing-edits-with-editoperation)
   * [Layer Editability](#layer-editability)
   * [Save and Discard Edits](#save-and-discard-edits)
   * [Versioned and Non-Versioned Edits](#versioned-and-non-versioned-edits)
     * [Versioned and File Geodatabase Edits](#versioned-and-file-geodatabase-edits)
     * [Non-Versioned Edits](#non-versioned-edits)
   * [Feature Inspector and Working with Attributes](#feature-inspector-and-working-with-attributes)
     * [Editing Subtypes](#editing-subtypes) 
   * [Annotation Features](#annotation-features)
   * [Chaining EditOperations](#chaining-editoperations)
 * [Snapping](#snapping)
 * [Edit Completed Event](#edit-completed-event)
 * [Feature Templates](#feature-templates)
   * [Accessing Feature Templates](#accessing-feature-templates)
   * [Creating and Modifying Feature Templates](#creating-and-modifying-feature-templates)
   * [Removing Feature Templates](#removing-feature-templates)
 * [Advanced Editing](#advanced-editing)
   * [EditOperation Callback](#editoperation-callback)
     * [Types of EditOperations](#types-of-editoperations)
     * [Error Scenarios](#error-scenarios)
     * [Aborting EditOperation Callbacks](#aborting-editoperation-callbacks)
     * [Refreshing the Map](#refreshing-the-map)
     * [Checking for Unsaved Edits](#checking-for-unsaved-edits)
     * [Exceptions](#exceptions)
   * [Edit Session](#edit-session)
   * [Edit Events](#edit-events)
     * [Row events](#row-events)
 
  
## Editing in ArcGIS Pro ##

The editing assembly is the entry point for performing all edits in ArcGIS Pro. It provides coarse grained classes for making edits to layers in the map in addition to directly editing feature classes through the Geodatabase API. When developing editing customizations, you can incorporate concepts and functionality from other assemblies, notably [Geometry](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geometry) and [Geodatabase](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase).

## Editing Controls

Deciding how your customization is exposed to the end user is usually the first decision you need to make. The application framework can be customized to add your own commands, tools, and modules. The type of customization to use is largely based on how the user will interact with it. The following sections provide an overview of the types of customizations.

### Commands ###
Commands are usually buttons or menu items on the UI. Their functions typically work with a selected set, a whole layer, or by manipulating the editing environment in some way. Commands do not interact with the display, so if you need to draw a sketch, select features, or define an area, you need to write a tool instead. The Save, Discard, and Delete controls on the Edit tab are examples of edit commands.

You can use the ArcGIS Pro Button template in Visual Studio to create an edit command.

### Tools ###
Tools allow you to interact with the display in some manner. Custom tools can be used to define areas, create a sketch, or select features for an edit operation.

#### Sketch Tools ####
Sketch tools are used to create an edit sketch in the display. The returned geometry is then used for further edit operations such as creating new or editing existing features.

You can use the ArcGIS Pro MapTool template in Visual Studio to create a sketch tool (A MapTool can sketch a feedback on the UI when its `this.IsSketchTool` property is set to true. For more information on MapTools, see the [MapTool](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Map-Exploration#maptool) section in the Map Exploration ProConcepts. The editing community samples contain many examples of sketch tools.

#### Construction Tools ####
Construction tools—such as the Point, Line, Polygon, and Circle tools—are used to create features in the template environment. Construction tools are sketch tools that also define the type of edit template geometry they are associated with.

You can use the ArcGIS Pro Construction Tool template in Visual Studio to create a construction tool. Configure the categoryRefID tag in the config.daml file for your tool to set the type of geometry the tool will be associated with.

### Modules ###
Every add-in creates a module that you can add custom code to. In an editing context, this can be used to set up event listeners for editing or application events when the module loads, assuming AutoLoad is true in the module configuration. See the Events section in this topic for more information on working with events.

## Performing Edits with EditOperation ##

All edits within Pro should be performed through the [EditOperation](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9482.html) class and its members. 

Edit operations perform 3 key functions:

1. Execute the operations against underlying datastores
2. Add an operation to the ArcGIS Pro OperationManager Undo/Redo stack
3. Invalidate any layer caches associated with the layers edited by the Edit Operation.

Edit operations can span multiple datastores.

The basic pattern to perform an edit is to instantiate the `EditOperation` class, set its name, call one or more members of the operation with the required parameters (e.g. Create, Clip, Cut, Modify,etc.), and execute the operation. On success, an  undo-able operation, using the name of the operation as its label, is placed on the Pro undo stack. If any aspect of the edit operation fails then the entire operation (if it contained multiple operations) is failed. The [ExecuteAsync and Execute](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9519.html) methods return a Boolean indicating the success of the edit. If the edit fails, returning false, the [ErrorMessage](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9569.html) property is populated with an error description if known.

Another aspect of editing in Pro that may be new to you if you are coming from ArcObjects is that editing in Pro is predominantly layer based and not feature class based. When using edit operations, most of the time you will be using a layer or standalonetable - a "MapMember" - as the input to edit operations and not feature classes or GDB table objects. Pro has a sophisticated caching mechanism and using the MapMembers with edit operations ensures that the underlying layer and table caches are invalidated after any edit. You can check if a feature layer is editable, using [BasicFeatureLayer.CanEditData](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11385.html). This property is a combination of the editability of the data source (read/write) and the `IsEditable` property of those classes, which represents the check box state on the "List by Editing" view of the table of contents.
 
EditOperations are commonly used in conjunction with MapTools that sketch or are "Construction Tools" being used to create new features. The Create method on the EditOperation has overloads to work with both layers and tables (i.e. MapMembers) or the current EditingTemplate. Create also has overloads to apply a predefined set of attributes to a new feature or row.

This example illustrates a create edit operation being executed inside the OnSketchCompleteAsync method of a Construction tool.

```c#
  protected override Task<bool> OnSketchCompleteAsync(Geometry geometry) {
    if (CurrentTemplate == null || geometry == null)
      return Task.FromResult(false);

    // Create an edit operation
    var createOperation = new EditOperation();
    createOperation.Name = string.Format("Create {0}", CurrentTemplate.Layer.Name);
    createOperation.SelectNewFeatures = true;

    // Queue feature creation
    createOperation.Create(CurrentTemplate, geometry);

    // Execute the operation
    return createOperation.ExecuteAsync();
  }

```

Note: this is the default code generated "out of the box" by the Construction tool template that comes with the Pro SDK. `CurrentTemplate` is a property of MapTool which is automatically set to the current Editing Template (based on the template selected on the Create Features dockpane).

In the following example, a new feature is being created using a feature layer selected from the current map. A dictionary is being used because we want to set default values for two of the attributes as well as the feature geometry:


```c#

   var polyLayer = MapView.Active.Map.GetLayersAsFlattenedList().First((l) => l.Name == "Polygons") as FeatureLayer;
   var polygon = .... ;//New polygon to use

   //Define some default attribute values
   Dictionary<string,object> attributes = new Dictionary<string, object>();

   attributes["SHAPE"] = polygon;//Geometry

   attributes["Name"] = string.Format("Poly {0}", ++count);
   attributes["Notes"] = string.Format("Notes {0}", count);

   //Create the new feature
   var op = new EditOperation();
   op.Name = string.Format("Create {0}", polys.Name);
   op.Create(polyLayer, attributes);
   await op.ExecuteAsync();

   if (!op.IsSucceeded) {
     //TODO: get the op.ErrorMessage, inform the user
   }

```

Edit operations can contain many edits all combined into a single "execute" or transaction (e.g. creation, modifying geometry and attributes, deleting features, etc.). The relevant edit operation methods are invoked, in code, in the order in which they are to be executed (by the "Execute" or "ExecuteAsync" method call). If a single operation specified within the execute fails then _all_ operations in the edit operation will be failed. On successful completion, a single operation is added to the Pro undo stack which will undo the entire set of underlying operations (caveat: [read about non versioned edits](#non-versioned-edits)&#41; in Pro. 


The following example shows a Clip, Cut, and Planarize operation on a single feature combined into a single edit operation:

```c#
   //Multiple operations can be performed by a single
   //edit operation.
   var op = new EditOperation();
   op.Name = "Clip, Cut, and Planarize Features";

   //Combine three operations, one after the other...
   op.Clip(featureLayer, oid, clipPoly);
   op.Cut(featureLayer, oid, cutLine);
   op.Planarize(featureLayer, new List<long>() { oid});

   //Execute them all together (in the order they were declared)
   await op.ExecuteAsync();

   if (!op.IsSucceeded) {
     //TODO: get the op.ErrorMessage, inform the user
   }
```

If one of the underlying operations fails then an error message is returned for the first operation that failed only. Combining individual operations in a single execute improves performance as all operations are combined into a single undo-able operation.

Edit operations can also combine operations across different datasets (i.e. layers and/or tables) whether sourced on data in the same datastore or different datastores. Under the covers, Pro establishes an edit session that spans all the datastores and all edits will be saved or discarded together at the conclusion of the edit session (the edit session ends when the user chooses to save or discard the edits or the Project is closed and the user is forced to save or discard the edits).

In this example, an edit operation is defined that edits two different feature layers. Which datastore their underlying datasets reference is irrelevant to the operation.

```c#

  var centerline = MapView.Active.Map.GetLayersAsFlattenedList().First((l) => l.Name == "streets") as FeatureLayer;
  var zip = MapView.Active.Map.GetLayersAsFlattenedList().First((l) => l.Name == "zipcodes") as FeatureLayer;

  //Get object id of centerline and zipcode to be updated (eg from selection,...)
  var oid_c = ...
  var oid_z = ...

  //Geometry for reshape of zip code poly
  var poly = ...

  Dictionary<string,object> attributes = new Dictionary<string, object>();
  attributes["NAME"] = "Main St.";
  attributes["COMMENT"] = "Updated road name";

   var op = new EditOperation();
   op.Name = "Update Streets and Zipcode";
   op.Modify(centerline, oid_c, attributes);
   op.Reshape(zip, oid_z, poly);

   await op.ExecuteAsync();

   if (!op.IsSucceeded) {
     //TODO: get the op.ErrorMessage, inform the user
   }

```

If either the modify or the reshape fails the entire operation is failed. On success, an undo-able operation "Update Streets and Zipcode" is placed on the undo/redo stack.

Refer to the [ProSnippets Editing](https://github.com/Esri/arcgis-pro-sdk/wiki/ProSnippets-Editing) for other examples of using EditOperation.

### Layer Editability ###
Edits can be attempted on all editable layers and standalone tables, determined by the [CanEditData](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11385.html) property on [BasicFeatureLayer](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11380.html), [StandAloneTable](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic12247.html) and [IDisplayTable](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11268.html). This property is a combination of the editability of the data source (read/write), and the [IsEditable](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7077.html) property of those classes which represents the check box state on the List by Editing view of the table of contents.

### Save and Discard Edits ###

Edits can be saved or discarded using asynchronous methods available on the Project instance object. These methods are awaitable and do not block the UI:

* Save edits: `await Project.Current.SaveEditsAsync();` [SaveEditsAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9204.html)
* Discard Edits: `await Project.Current.DiscardEditsAsync();` [DiscardEditsAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9197.html)
* Has Edits: `Project.Current.HasEdits` [HasEdits](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9218.html)

Edits can be undone or redone via the `OperationManager` class. To access the operation manager containing your edits, use the `Map.OperationManager` property on the map (or scene) that contains the data you are editing. For example:

```c#
   //Undo all edits on the current map
   var operationMgr = MapView.Active.Map.OperationManager;
   while (operationMgr.CanUndo)
      await operationMgr.UndoAsync();


   //Redo the last edit 
   if (operationMgr.CanRedo)
      await operationMgr.RedoAsync(); 

```

MapViews with the same underlying map or scene always share the operation manager. Access `MapView.Active.Map.OperationManager` to get the operation manager instance associated with the currently active view. This is important if your edit code is executing as part of a MapTool or other component that always works on data in whichever map or scene is active.

### Versioned and Non-Versioned Edits ###

#### Versioned and File Geodatabase Edits ####

When editing a feature layer using versioned data or data from a file geodatabase then those edits (i.e. "operations") are undo-able and an entry will be placed on Pro's Undo/Redo stack for each edit. The first edit executed against a versioned or file geodatabase dataset (via code or the UI) creates an edit session within Pro. The edit session can contain edits across different datasets <u>and different datastores</u>. All of the edits within the edit session are either applied or discarded depending on whether you choose to save or discard the edit session. However versioned and non-versioned edits cannot be mixed in the same session. All pending versioned and file geodatabase edits must be saved or discarded before executing any operations against non-versioned data. Attempting to execute edit operations against non-versioned data when there are pending edits for versioned or file geodatabase data will throw an exception "Edit operation failed. This data is currently locked by another use and cannot be saved".

&nbsp;&nbsp;![EditingException.png](http://Esri.github.io/arcgis-pro-sdk/images/ProConcepts_Editing/EditingException.png "Edit operation failed")

#### Non-Versioned Edits ####

Within enterprise geodatabases it is possible to maintain non-versioned datasets. When editing MapMembers using non-versioned data any edits are applied immediately to the non-versioned data. They cannot be undone. An edit session is not started and individual edits are automatically saved (or failed) when they are executed (in reality, an edit session _is_ started for the non-versioned edit but it is completed with an automatic save or rollback on failure of each individual non-versioned edit). Attempting to execute a non-versioned edit when there are pending versioned or file geodatabase edits will throw an exception (see above).

Non-versioned edits should not be mixed in the same edit operation as versioned and file geodatabase edits. However it is, technically, possible if the non-versioned edits are executed _first_ before there are any pending edits for versioned and file geodatabase data.

In general, the correct pattern for performing non-versioned edits is as follows:

```c#

   //First: Ensure there are no pending edits
   if (Project.Current.HasEdits) {
      //Because there are pending edits, you have three choices:
      //
      //1. Prompt the user and ask them to save or discard, or
      //2. Save or discard them automatically, or
      //3. Bail

      //TODO implement logic relevant to your choice
      //For example, we choose "#3" and bail

      MessageBox.Show("Please save or discard your pending edits first", "Edit Operation Cancelled");
      return;
   }

   //Now, assuming other edits are not executing in the background,
   //it is safe to execute non-versioned edits
   var nonVersionedLayer = ...
   var attribs = ....
   var polyLine = ...

   var op = new EditOperation();
   op.Modify(nonVersionedLayer, oid, attribs);
   op.Reshape(nonVersionedLayer, oid, polyLine);
   await op.ExecuteAsync();//Execute the edits. They are not undo-able!

  //Note: Project.Current.HasEdits will be false after executing the EditOperation, there is nothing to save

```

### Feature Inspector and Working with Attributes ###

For updating attribute values of features, the Editor extension provides a convenient utility class called  [Inspector](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9684.html) class. The basic pattern for using inspector is: 

1. Instantiate an inspector instance (`var inspector = new Inspector();`)
2. Load (the attributes) of one or more features into the inspector (`inspector.Load(...)` or `inspector.LoadAsync(...)`). This will load joined data.
3. Use indexer-style access (via the "[" and "]" brackets) by field index or name to set attribute values.
4. Call `Inspector.ApplyAsync()` or use EditOperation `Modify(inspector)` to apply the attribute updates to the set of features.

The `Inspector.ApplyAsync()` method applies and saves the changes in one shot (there is _no_ undo). Whereas EditOperation `Modify(inspector)` will apply the changes and add an undo operation to the Pro undo/redo stack on `EditOperation.Execute`.

Note: All features loaded into the inspector must be from the same feature layer. Only feature values that are _modified_ in the inspector are applied to the loaded feature(s). If tables are joined to the feature layer then the joined attributes are loaded also.

In this example, the attributes for one feature are loaded and a name attribute is modified.

```c#
  var inspector = new Inspector();
  await inspector.LoadAsync(roads, oid);
  inspector["NAME"] = "New name";

  var op = new EditOperation();
  op.Name = string.Format("Modify Road {0}",oid) ;
  op.Modify(inspector);
  await op.ExecuteAsync();

  //Or
  //await inspector.ApplyAsync(); //but no undo

```

Feature geometry can be updated as well as attributes simply by setting the `"SHAPE"` field to the new geometry value.

```c#
  var poly = .... 
  var inspector = new Inspector();
  inspector.Load(...);
  inspector["NAME"] = "New name";

  inspector.Shape = poly;
  //Or...where "SHAPE" is the name of the shape field
  //inspector["SHAPE"] = poly;

  //Elsewhere
  await inspector.ApplyAsync();
```

In this example the first features selected by a zipcode polygon are loaded. Their "Zipcode" attribute is modified:

```c#

var zipcode = 92373;
var zippoly = ...;
var inspector = new Inspector();

//Select all visible features that are within the polygon
//Get the first layer that has features selected...
//TODO: Enumerate on all the layers in the selection...
//
var kvp = MapView.Active.SelectFeatures(zippoly, isWhollyWithin: true).FirstOrDefault(k => k.Value.Count > 0);
if (kvp.Key != null) {
   await inspector.LoadAsync(kvp.Key, kvp.Value);
   //If the layer has a field called Zipcode, set its value
   //and update all the selected features
   if (inspector.HasAttributes && inspector.Count(a => a.FieldName == "Zipcode") > 0) {
      inspector["Zipcode"] = zipcode;
      var op = new EditOperation();
      op.Name = string.Format("Updated {0} Zipcode to {1}",
                        kvp.Key.Name, zipcode);
      op.Modify(inspector);
      await op.ExecuteAsync();
    }
}

```

The inspector can also be used as a convenient short-cut for querying the attributes of a single feature (if a set of features has been loaded then the attribute values for the first feature in the set of object ids are loaded only). The attributes can be accessed using either the indexer-style access with field name or index and via enumeration - `foreach(var attrib in inspector)` - as the inspector implements a `IEnumerator<Attribute> GetEnumerator()` method. 

#### Editing Subtypes ####

Subtype fields should be updated with the `Inspector.ChangeSubtype(int code, bool propogate)` method. Set the propagation parameter to true to ensure domain values on other fields are given default values to match the new subtype value. The subtype field can be referenced by name, if known, or via the [SubtypeAttribute](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9731.html) property on the inspector.

In this example a _set_ of features for a specified subtype are all loaded into an inspector. Their subtype is changed to a new subtype:
 

```c#

   var status = await QueuedTask.Run(() => 
   {
        var fcdef = roads.GetFeatureClass().GetDefinition();
        //equivalent to "inspector.SubtypeAttribute.FieldName"
        var subtypeField = fcdef.GetSubtypeField();

        int code = fcdef.GetSubtypes().First(s => s.GetName().Equals("Backroad")).GetCode();
        int new_code = fcdef.GetSubtypes().First(s => s.GetName().Equals("Country road")).GetCode();

        //Select features with the current subtype code "code"
        var qf = new QueryFilter {WhereClause = string.Format("{0} = {1}", subtypeField, code)};
        var select = roads.Select(qf);

        //Load them
        var inspector = new Inspector();
        inspector.Load(roads, select.GetObjectIDs());

        //Change subtype for all features in the set
        //Note: "propogate" param is set to true.
        inspector.ChangeSubtype(new_code, true);

        var op = new EditOperation();
        op.Name = "Change Subtype";
        op.Modify(inspector);
        op.Execute();
        return new Tuple<bool, string>(op.IsSucceeded, op.ErrorMessage);
    });
```

### Annotation Features ###

Annotation features differ from other geodatabase features in a few small but fundamental ways. It is important to keep these in mind when developing custom annotation editing tools.

Firstly an annotation feature class stores polygon geometry.  This polygon is the bounding box of the text of an annotation feature.  The bounding box is calculated from the text string, font, font size, angle orientation and other text formatting attributes of the feature.  It is automatically updated by the application each time the annotation attributes are modified.  You should never need to access or modify an annotation feature's polygon shape. 

The text attributes of an annotation feature are represented as a [CIMTextGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic5720.html).  The CIMTextGraphic contains the text string, text formatting attributes (such as alignment, angle, font, color, etc), and other information (such as callouts and leader lines).  It also has a shape which represents the baseline geometry that the annotation text string sits upon.  For annotation features this CIMTextGraphic shape can be a point, polyline (typically a two point line or Bezier curve), multipoint or geometryBag.  It is this shape that you will typically interact with when developing annotation tools. For example when creating annotation features, the geometry passed to the `EditOperation.Create` method is the CIMTextGraphic geometry. 

Another key concept when dealing with annotation is the annotation feature class schema. In ArcGIS Pro, the only fields guaranteed to exist in an annotation schema are **AnnotationClassID**, **SymbolID**, **Element**, **FeatureID**, **ZOrder** and **Status** along with the system **ObjectID** and **Shape** fields. All other fields which store text formatting attributes (such as TextString, FontName, VerticalAlignment, HorizontalAlignment etc) are not guaranteed to exist in the physical schema. This is different from the annotation schema in ArcGIS 10x where all fields existed and were unable to be deleted. In ArcGIS Pro, these text formatting fields are able to be deleted by the user if they exist; they are no longer designated as protected or system fields.  If you are writing or porting tools that create or modify annotation features, it is essential to take this important concept into account.

Due to the complexities of having to cater for possible differences in the annotation schema, the recommended way to access or modify annotation features at ArcGIS Pro 2.1 is to interact with the CIMTextGraphic.  Do **not** use the Inspector object as you would with normal point, polyline or polygon features.  

Two sets of code follow - the first shows how to access an annotation feature and it's CIMTextGraphic in a read-only manner. This should be used only if you are interested in accessing the annotation attributes. The second example should be used if you are wishing to modify the CIMTextGraphic.  These are the patterns required at ArcGIS Pro 2.1.  Further work on the annotation editing API is planned for ArcGIS Pro 2.2 and additional patterns for accessing and modifying annotation attributes will be available at that time.

#### Accessing an annotation feature and its CIMTextGraphic in a read-only manner
This code snippet references the [BasicFeatureLayer.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11391.html) method which uses a recycling cursor in the search. This is acceptable as we are only accessing the CIMTextGraphic attributes. Cast the search result to an [AnnotationFeature](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17399.html) and use the [GetGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17405.html) method to retrieve the CIMTextGraphic.

```cs
   // must be executed on the MCT - wrap in a QueuedTask.Run

   Geometry textGraphicGeometry = null;
   string textString = "";

   // query for a feature
   QueryFilter qf = new QueryFilter();
   qf.WhereClause = "OBJECTID = " + oid.ToString();


   // BasicFeateureLayer.Search uses a recycling cursor 
   // since we are just retrieving attributes it's ok
   using (var rowCursor = annoLayer.Search(qf))
   {
     rowCursor.MoveNext();
     if (rowCursor.Current != null)
     {
       // cast to an AnnotationFeature
       ArcGIS.Core.Data.Mapping.AnnotationFeature annoFeature = rowCursor.Current as ArcGIS.Core.Data.Mapping.AnnotationFeature;
       if (annoFeature != null)
       {                  
         // get the graphic
         var graphic = annoFeature.GetGraphic();
         // cast to a CIMTextGraphic
         var textGraphic = graphic as CIMTextGraphic;
         if (textGraphic != null)
         {
           // get the shape
           textGraphicGeometry = textGraphic.Shape;

           // get the text
           textString = textGraphic.Text;
         }
       }
     }
   }

   // do something with textGraphicGeometry and textString

```

#### Modifying the CIMTextGraphic of an annotation feature
As with standard editing, any edits to annotation features need to wrapped in an EditOperation; at ArcGIS Pro 2.1 you must use the [EditOperation.Callback](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9494.html) method when modifying the CIMTextGraphic.  This methodology also requires the use of a non-recycling cursor via [Table.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html). After the CIMTextGraphic attributes have been modified, don't forget to call [SetGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17409.html) on the annotation feature to set the feature with the updated CIMTextGraphic, [Store](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7606.html) to commit the change and invalidate the context to refresh the display cache. 

```cs
   // must be executed on the MCT - wrap in a QueuedTask.Run

   var op = new EditOperation();
   op.Name = "Update annotation symbol";
   op.SelectModifiedFeatures = true;
   op.SelectNewFeatures = false;

   // use the callback method
   op.Callback(context =>
   {
     // find the feature
     QueryFilter qf = new QueryFilter();
     qf.WhereClause = "OBJECTID = " + oid.ToString();

     // get the table
     using (var table = annoLayer.GetTable())
     {
       // make sure you use a non-recycling cursor so you can update
       using (var rowCursor = table.Search(qf, false))
       {
         rowCursor.MoveNext();
         if (rowCursor.Current != null)
         {
           ArcGIS.Core.Data.Mapping.AnnotationFeature annoFeature = rowCursor.Current as ArcGIS.Core.Data.Mapping.AnnotationFeature;
           if (annoFeature != null)
           {
             // get the CIMTextGraphic
             var textGraphic = annoFeature.GetGraphic() as CIMTextGraphic;
             if (textGraphic != null)
             {
               // change the text 
               textGraphic.Text = "Hello World";

               // get the symbol reference
               var cimSymbolReference = textGraphic.Symbol;
               // get the symbol
               var cimSymbol = cimSymbolReference.Symbol;

               // change the color
               cimSymbol.SetColor(ColorFactory.Instance.RedRGB);

               // update the symbol
               textGraphic.Symbol = cimSymbol.MakeSymbolReference();

               // update the CIMTextGraphic on the annotation feature
               annoFeature.SetGraphic(textGraphic);

               // store
               annoFeature.Store();

               // refresh the cache
               context.Invalidate(annoFeature);
             }
           }
         }
       }
     }
   }, annoLayer.GetTable());

```

Properties exist on the CIMTextGraphic to allow you to alter the text, symbol color, vertical alignment, horizontal alignment, font size etc. 

```cs
   // change the text 
   textGraphic.Text = "Hello World";

   // get the symbol reference
   var cimSymbolReference = textGraphic.Symbol;
   // get the symbol
   var cimSymbol = cimSymbolReference.Symbol;

   // change the color
   cimSymbol.SetColor(ColorFactory.Instance.RedRGB);

   // change the horizontal alignment
   var cimTextSymbol = cimSymbol as CIMTextSymbol;
   cimTextSymbol.HorizontalAlignment = HorizontalAlignment.Center;

   // update the symbol
   textGraphic.Symbol = cimSymbol.MakeSymbolReference();
```

See the [ProGuide Annotation Construction Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Construction-Tools) and the accompanying [ProGuide Annotation Editing Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Editing-Tools) for examples of building construction and editing tools for annotation features that cover some of the concepts discussed above. 

### Chaining EditOperations ###

As previously mentioned, an edit operation can contain many edits all combined into a single "execute" transaction. For example I can create a new feature, modify a second feature and delete a third feature all within the same EditOperation, thus having one item on the undo/redo stack. Undoing that one item will undo all 3 edits at once. 

In some circumstances your edits may be dependent on the results of a previous edit being committed yet you still want all the edits to be grouped as one entry in the undo/redo stack.  For example you may wish to create a feature and add an attachment to that feature. You cannot queue the Create and AddAttachment methods in the same EditOperation because the AddAttachment method signature requires the objectID of the created feature which does not exist until the Create has been committed to the database. Thus you are restricted to calling these methods in two separate EditOperations.  This causes a problem as each EditOperation will add an item on to the undo/redo stack, which is not your desired solution. 

The answer to this is to _chain_ the second edit operation to the first. A chained operation is simply an EditOperation that links to a previous EditOperation allowing all edits from both operations to be part of the same undo/redo item. You use a chained operation when the edit you require is dependent on the results of previous edits being committed and you want the combined group of edits to be linked together and treated as one item on the undo/redo stack.

Returning to the attachment example, the first edit operation creates the feature and obtains the objectID when the operation is executed.  After the first EditOperation has successfully completed, create a chained operation. This second chained operation will add the attachment using the objectID of the newly created feature. Because these operations are linked they are treated as a single operation (which will either apply or undo the creation and add attachment _together_).


The code snippet below illustrates this example of a chained edit linking the Create and AddAttachment methods

```c#
      //create a feature and add an attachment as one operation.
      return QueuedTask.Run(() =>
      {
        //create an edit operation and name.
        var op1 = new EditOperation();
        op1.Name = string.Format("Create point in '{0}'", CurrentTemplate.Layer.Name);

        //create a new feature and return the oid.
        long newFeatureID = -1;
        op1.Create(CurrentTemplate, geometry, oid => newFeatureID = oid);
        // newFeatureID is populated when the operation executes
        bool result = op1.Execute();

        if (result)
        {
          //create a chained operation from the first
          var op2 = op1.CreateChainedOperation();

          // add the attachment
          op2.AddAttachment(CurrentTemplate.Layer, newFeatureID, @"C:\Hydrant.jpg");
          op2.Execute();
          return new Tuple<bool, string>(op2.IsSucceeded, op2.ErrorMessage);
        }

        return new Tuple<bool, string>(op1.IsSucceeded, op1.ErrorMessage);
      });
```


## Snapping ##

On the UI, you can toggle snapping, set the snap modes (point, edge, vertex, and so on) and tolerance through the snapping drop-down menu and options dialog box from the Snapping group on the Edit tab. Additionally, you can control what layers to snap to through the List by Snapping view in the contents pane. The snapping API reflects these UI options.

The following example enables snapping on the UI and sets some snapping environment options:

```C#
//Using ArcGIS.Desktop.Mapping
//enable snapping
Snapping.IsEnabled = true;

//Enable a snap mode, others are not changed.
Snapping.SetSnapMode(SnapMode.Point,true);
      
//Set multiple snap modes exclusively. All others will be disabled.
Snapping.SetSnapModes(SnapMode.Edge, SnapMode.Point);
      
//Set snapping options via get/set options
var snapOptions = Snapping.GetOptions(myMap);
snapOptions.SnapToSketchEnabled = true;
snapOptions.XYTolerance = 100;
Snapping.SetOptions(myMap,snapOptions);
```

The following example shows setting some general snapping options and set snapping availability for all polyline layers in the current map:

```C#
 internal static async Task ConfigureSnappingAsync() {
     //General Snapping
     Snapping.IsEnabled = true;
     Snapping.SetSnapMode(SnapMode.Edge, true);
     Snapping.SetSnapMode(SnapMode.End, true);
     Snapping.SetSnapMode(SnapMode.Intersection, true);

     //Snapping on any line Feature Layers that are not currently snappable
     var flayers = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().Where(
                l => l.ShapeType == esriGeometryType.esriGeometryPolyline && !l.IsSnappable).ToList();

     if (flayers.Count() > 0) {
         //GetDefinition and SetDefinition must be called inside QueuedTask
         await QueuedTask.Run(() => {
            foreach (var fl in flayers) {
               var layerDef = fl.GetDefinition() as CIMGeoFeatureLayerBase;
               layerDef.Snappable = true;
               fl.SetDefinition(layerDef);
            }
         });
     }
  }
```

Note: to use the snapping environment in a custom MapTool, set the tool's [UseSnapping](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic10040.html) property to true (usually in the constructor). The snapping environment can be changed at any time during the sketch as required.

```c#

internal class MyCustomTool1 : MapTool {

        public MyCustomTool1() {
            IsSketchTool = true;
            UseSnapping = true; //Use snapping
            SketchType = SketchGeometryType.Line;

```

## Edit Completed Event ##

Add-ins can subscribe to the `ArcGIS.Desktop.Editing.Events.EditCompletedEvent` to be notifed when any create, modify, and delete has completed. The event is published **after** the `EditOperation.Execute` (or ExecuteAsync) has completed. The EditCompletedEvent cannot cancel any of the edit operations that triggered it. The `EditCompletedEventArgs` event argument contains a list of all creates, modified, and deletes by object id per MapMember (layer or standalone table).

In this example, the code registers for the EditCompletedEvent in the constructor of the (MapTool) class. The callback `OnEditComplete` will be fired every time an EditOperation completes.

```c#

namespace TestEditEvents {

    internal class TestEventsTool : MapTool {

        private SubscriptionToken _token;
        public TestEventsTool() {
          _token = EditCompletedEvent.Subscribe(OnEditComplete);
          ...
        }

        protected Task OnEditComplete(EditCompletedEventArgs args) {
   
          //These are all 'IReadOnlyDictionary<MapMember, IReadOnlyCollection<long>>'
          var creates = args.Creates;
          var modifies = args.Modifies;
          var deletes = args.Deletes;

          foreach (var item in creates) {
             MapMember layerOrTable = item.Key;
             IReadOnlyCollection<long> oids = item.Value;

             // do something 
           }

            return Task.FromResult(0);
         }

        
         //Perform an edit
         protected override Task<bool> OnSketchCompleteAsync(Geometry geometry) {

            // Create an edit operation
            var op = new EditOperation();
            op.Name = string.Format("Create {0}", CurrentTemplate.Layer.Name);
            op.SelectNewFeatures = true;

            // Queue feature creation
            op.Create(CurrentTemplate, geometry);

            // Execute the operation
            op createOperation.ExecuteAsync();//EditCompletedEvent fires when
                                              //ExecuteAsync has finished
        }
    }
}

```

There are also a set of row-level events: `RowCreatedEvent`, `RowChangedEvent`, and `RowDeletedEvent` that capture creates, modifies, and deletes per layer/table as they occur.  Please refer to the [Edit Events](#edit-events) topic in the Advanced section for more information on row-level events.

## Feature Templates ##

Feature templates are a central concept in the editing environment in ArcGIS Pro. Creating features using the editor relies on the use of feature templates.

Map authors create and manage feature templates with the Manage Templates pane, accessed from the Templates button in the Manage Edits group on the Edit tab. The map author can modify the default attribute values and set the default construction tool used to create the new type of feature.

Every feature template is associated with a feature layer. When a layer is persisted, as a layer file or in a project, the feature templates are stored as part of the layer's definition.

### Accessing Feature Templates ###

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

### Creating and Modifying Feature Templates ###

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

### Removing Feature Templates ###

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


## Advanced Editing ##

### EditOperation Callback ###

The edit operation defines the transactional scope for multiple edits so that the edits can be performed as a single atomic operation whereby failure in performing any edit within the specified group of edits will cause all other edits in the group to fail to be performed as well.

There are two distinct patterns when performing edits with the edit operation: 
* Working with layers within maps. This is the most common method for performing edits and uses methods on the EditOperation class (e.g., Create, Delete, Modify, and so on). Refer to [Performing Edits](#performing-edits-with-editoperation).

* Working directly with feature classes and tables in the [datastore](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore)—Using the Callback method and working with [RowCursors](https://github.com/Esri/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#search). This is the subject of this topic.

There are certain instances where you need to perform edits that span both GIS and non-GIS data and the edits (GIS and non-GIS) must be applied (or undone) <u>within a single edit operation</u>. For example, you create a new parcel feature in the Geodatabase and need to insert a row into one or more assessor tables, or you modify an asset in the GIS (facility, customer, utility related) and need to propagate the change to related business tables (non-GIS). To edit GIS and non-GIS data within an operation you use the `EditOperation.Callback()` method.

The edits to be performed in the edit operation to the GIS and non-GIS data must be specified as an [Action&lt;T&gt;](https://msdn.microsoft.com/en-us/library/018hxwa8%28v=vs.110%29.aspx) (where T is [IEditContext](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9466.html)) to the [Callback](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9494.html) method on the EditOperation class. The "called back" `Action` or _delegate_ should be implemented using row cursors to perform the edits. 

It should be noted that the edit operation is not executed when the Callback is set up. This should be thought of as an act of telling EditOperation what needs to be executed when the edit operation is executed. When `EditOperation.ExecuteAsync` (or `EditOperation.Execute`) is called, the edit operation will perform the edits specified in the Action delegate when the edit operation is executed in transactional scope.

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

#### Types of EditOperations ####

There are two types of edit operations that can be performed:

* Long edit operations. Long edit operations have the following characteristics:

    - They are performed on versioned and file geodatabase data
    - They support Undo and Redo.
    - They start an edit session if one is not already started
    - All edits are either saved or discarded (in the current edit session). Save or discard closes the existing edit session. 

Typically, a long edit operation is used when it is not known in advance whether or not an edit operation will be saved. Since only file geodatabase datasets and versioned enterprise geodatabase datasets support an ability to undo or redo edits performed on these datasets, it is logical that only file geodatabase and enterprise datasets can be edited using long edit operations. 

* Short edit operations. Short edit operations have the following characteristics:

   - They are performed on non-versioned data
   - They are either saved (on success) or undone (on failure) immediately.
   - They do not support Undo or Redo.
   - They do not participate in an edit session.

These are the edit operations that are not added to the undo/redo stack and cannot be discarded once the operation is complete. The edit operation boundary and edit session boundary are the same in the case of a short edit operation (which is the scope of the EditOperation Callback). A new edit session is started when the non-versioned edit executes and is closed automatically when the "short" edit operation completes. Since non-versioned enterprise geodatabase datasets do not support undo/redo, these datasets should only be edited in a short edit operation.  If an edit session is already in-progress when a short edit operation is executed then the short transaction fails.  In future releases, support for editing file geodatabase or versioned enterprise geodatabase datasets in a short edit operation may be provided.

The EditOperation class has an `EditOperation.EditOperationType` property, which is of enum type [EditOperationType](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9479.html) having possible values of both `Long` and `Short`. In the application, the editor works on layers and stand-alone tables in the project. These members inherently know their data source and version state. For most edits, the editor determines the type of transaction to use based on the data sources in the edit operation. If the EditOperation.EditOperationType is not set, there will be an attempt to infer the EditOperationType based on the type of dataset (file geodatabase or enterprise geodatabase) and the VersionRegistrationType (in the case of enterprise geodatabase datastores) passed into the Callback.

The EditOperationType inference is based on the following rules:

* If the dataset is either a file geodatabase dataset or a versioned enterprise geodatabase dataset, the EditOperationType will be inferred as `Long`.
* If the dataset is a non-versioned enterprise geodatabase dataset, the EditOperationType will be inferred as `Short`. 
Keep in mind that if there are existing edits for that datastore in the project, the EditOperation execution will fail. In future releases, intelligence may be added to infer that edit operations whose callbacks have non-versioned datasets passed into them should be executed in `Long` (albeit non-undoable) EditOperations when there are existing edits in the project.
* If multiple datasets from the same datastore are passed into the callback, all of the datasets should be of the same VersionRegistrationType. Otherwise, the edit operation execution will fail. This is true whether or not the EditOperationType is inferred.  
* If multiple datasets from different datastores are passed in, for each set of datasets belonging to a datastore, an internal edit operation and session will be started based on the rules previously discussed. However, for all practical purposes, all the edits will be considered as being part of a single edit operation whose type would be inferred according to the rules discussed above.

Though the EditOperationType can be inferred, the property is provided as a way to guard against unexpected behavior. For example, if you expected a certain edit to happen only on non-versioned tables, setting the EditOperationType to `Short` provides a guard against a circumstance where the table being edited was inadvertently registered as versioned. Conversely, setting the EditOperationType to `Long` guards against an edge condition where if the <u>first</u> edit operation were performed on non-versioned data, because there would be no session established, the edit would succeed and the EditOperationType would be inferred to `Short` (not `Long`). Setting EditOperationType to `Long` guards against this edge case.

#### Error Scenarios ####

An error will be thrown upon the following scenarios:
* Irrespective of existing edits for a datastore, an EditOperation that is marked as Short and a file geodatabase or versioned enterprise geodatabase dataset is passed into the Callback on the EditOperation.
* Irrespective of existing edits for a datastore, an EditOperation that is marked as Long and a non-versioned enterprise geodatabase dataset is passed into the callback on the EditOperation.
* Given that, for a datastore, there are edits that have not been saved or discarded, an EditOperation that is marked as Short.

#### Aborting EditOperation Callbacks ####

Edit Operations can be aborted only if the Callback method is used to edit datasets from [datastores](/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore). 

To abort an edit operation, use the [Abort](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9471.html) method on the EditOperation object. This causes the transaction to abort (i.e., all changes are rolled back, and the edit operation result will be false with the error message having the value specified when the abort was made). 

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
        context.Abort("This is the ErrorMessage");
      
      //Edit2
      //…..
    }
```

In the above code, the ExecuteAsync result will be false, and the ErrorMessage would be "This is the ErrorMessage".

#### Refreshing the Map ####

Refreshing the map (or the attributes table) is only needed when the Callback method is used to edit datasets from [datastores](/ArcGIS/arcgis-pro-sdk/wiki/ProConcepts-Geodatabase#datastore).
 
To refresh the map to reflect changes made in the data, call the [IEditContext.Invalidate](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9474.html) method on the IEditContext parameter on the Action delegate passed into the callback. 

```C#
public async Task MakeEdits()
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

#### Checking for Unsaved Edits

As described before, [Project.Current.HasEdits](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9218.html) specifies if the Project has unsaved edits. If the project has more than one datasource, this would be true if there are edits to data in any datasource.

In order to provide this info at a more granular level, the [HasEdits](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9218.html) method on the [Datastore](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic6968.html) provides capability to find out if there are edits to data within a specific datastore. It should be noted that the [HasEdits](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9218.html) is an indication of whether there are edit operations executed in the current edit session that have not been saved yet. This means that when a short edit operation is executed, the HasEdits will be false at the end of the execution because the edit session is saved implicitly. But, once the first long edit operation is executed successfully, the HasEdits will be returned as true until either `Project.Current.SaveEditsAsync` or `Project.Current.DiscardEditsAsync` is called.


#### Exceptions

* Although it's recommended that file geodatabase and versioned enterprise geodatabase datasets should be edited in long edit operations, in future releases, the ability to perform edits on file geodatabase and versioned enterprise geodatabase datasets in short edit operations may be added.
* Although it's recommended that, in a long edit operation, only file geodatabase and versioned enterprise geodatabase datasets be edited, and all the datasets being edited in the edit operation have to pass in as arguments to the callback, you could omit passing in a non-versioned dataset to the callback while actually editing that dataset in the edit operation. This will not fail, but undo or discard will not rollback the changes made to the non-versioned dataset.
* Currently, there are no events being raised for Relationship class edits. This also includes the foreign key of the destination being changed or deleted.
* For file geodatabase datasets, within the first edit operation, the HasEdits method will return false until the edit operation is complete. 

### Edit Session ###

An edit session is a collection of sequential edit operations, where each edit operation is a collection of edits—creates, deletes and changes to datasets in a datastore—and this collection of edits is performed atomically.

In ArcGIS Pro, the edit session starts when the first edit operation is executed. The life of the edit session differs depending on the EditOperationType of the edit operation that's executed first.

If there are no edits in the project, in the case of a long edit operation, when the operation is executed, the edit session starts on the underlying datastore containing that data, and the code specified in the operation is executed. All additional long edit operations are included in the edit session and once Save Edits (ArcGIS.Desktop.Core.Project.Current.SaveEditsAsync()) or Discard Edits (ArcGIS.Desktop.Core.Project.Current.DiscardEditsAsync()) is called on the project, the undo/redo stack is cleared and the edit session is closed. 

The ability to save or discard an edit session is accessible through the ArcGIS.Desktop.Core.Project.Current singleton ([Example](http://www.dofactory.com/net/singleton-design-pattern)) object, which is of type ArcGIS.Desktop.Core.Project.

For undoable edit sessions, the edit session stays active until either `Project.Current.SaveEditsAsync` or `Project.Current.DiscardEditsAsync` is called. Until then, long edit operations can be undone or redone. Once the session is saved or discarded, the undo stack is cleared of these operations.

With short edit operations, each edit operation is treated as an individual session. If the first edit operation is performed on non-versioned or non-undoable data, the edit proceeds and is committed on success. The edit will not be placed on the undo stack. Even though you can call `Project.Current.SaveEditsAsync` or `Project.Current.DiscardEditsAsyn`, they are effectively no-ops. Calling undo or redo will also be no-ops because the edit session will be completed at the end of each non-undoable edit operation. This is technically a short transaction, but since the edit is committed immediately, the editor can start a new transaction, long or short, with the next edit.


### Edit Events ###

The editing assembly provides events to listen for changes to objects at row level and for the execution of an edit operation. The specific events in the `ArcGIS.Desktop.Editing.Events` namespace are as follows:

* [EditCompletedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9762.html)—Raised when an EditOperation execution is completed successfully.
* [RowCreatedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9824.html)—Raised when a row is created (Table.CreateRow()/FeatureClass.CreateRow())
* [RowChangedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9808.html)—Raised when a row is modified (Row.Store()/Feature.Store())
* [RowDeletedEvent](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9831.html)—Raised when a row is deleted (Row.Delete()/Feature.Delete())


The following example subscribes to all types of events and reads the EventArgs:

```C#
protected void SetupEvents()
{
  //Subscribe to editevents
  var editComplete = EditCompletedEvent.Subscribe(onEditComplete);

  //Subscribe to row events
  QueuedTask.Run(() =>
  {
    var featLayer = MapView.Active.GetSelectedLayers().First() as FeatureLayer;
    var layerTable = featLayer.GetTable();

    //Subscribe to row events for a layer
    var rowCreateToken = RowCreatedEvent.Subscribe(onRowEvent, layerTable);
    var rowChangeToken = RowChangedEvent.Subscribe(onRowEvent, layerTable);
    var rowDeleteToken = RowDeletedEvent.Subscribe(onRowEvent, layerTable);
  });

  
}

protected Task onEditComplete(EditCompletedEventArgs args)
{
  //Show the count of features changed
  Console.WriteLine("Creates: " + args.Creates.Values.Sum(list => list.Count).ToString());
  Console.WriteLine("Modifies: " + args.Modifies.Values.Sum(list => list.Count).ToString());
  Console.WriteLine("Deletes: " + args.Deletes.Values.Sum(list => list.Count).ToString());
  return Task.FromResult(0);
}

protected void onRowEvent(RowChangedEventArgs args)
{
  //Show the type of edit
  Console.WriteLine("RowEvent " + args.EditType.ToString());
}

```

In this example, you select two features from a feature layer and delete them:

```c#

  var featLayer = MapView.Active.GetSelectedLayers().First() as FeatureLayer;
  var oid1 = ...
  var oid2 = ...

  var op = new EditOperation();
  op.Name = string.Format("Deleted {0},{1}",oid1,oid2);
  op.Delete(featLayer, new List<long> {oid1, oid2});
  await op.ExecuteAsync();


```

The `op.ExecuteAsync()` will result in one EditCompletedEvent and two RowDeletedEvents being published. 

The row events are published _during_ the execution of the edit operation, whereas the EditCompletedEvent is published _after_ the entire edit operation has completed. You can cancel the edit operation during the row events but not in the EditCompletedEvent. In each event type, the EventArgs object provides more information about the edit itself. In your customization, you can choose which event to subscribe to according to your needs.

You should subscribe to events in a logical context. For example, you could set up the events in a module without any controls so that the events would fire globally for any project and any edit. Alternatively, you could set them up for a particular custom tool or toggle them through a button. Events should be unsubscribed when no longer required (e.g., on tool deactivate or module uninitialize) depending on how they were established.

#### Row Events ####

In ArcGIS Pro, the row events are public, but the subscription is on a per-dataset basis.
To listen to `RowCreatedEvent`, `RowChangedEvent`, and `RowDeletedEvent`, you subscribe to a public event by calling the static Subscribe on the event and passing in the Table or FeatureClass. If there was an edit performed of a specific type on a specific table or feature class, an event would be raised, which would cause only the event handler that was passed into the Subscribe call with that table or feature class that was edited. 

For example, table1 and table2 are two tables on a geodatabase and Subscribe was called on the RowCreatedEvent with Method1 as the event handler with the ArcGIS.Core.Data.Table object corresponding to table1 as the table argument. When a row is created in table1, only then is Method1 executed. Creating rows in table2 will not invoke Method1 (unless a second Subscribe call is made with Method1 with the ArcGIS.Core.Data.Table object corresponding to table1 as the table argument).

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
Similar to EditOperation.Callback, CountiesChangedEventHandler serves as the delegate/callback to be called when the event is raised. When `RowChangedEvent.Subscribe` is executed, the callback specified is registered with the editor. It is only when the event is raised that the callback code will be executed.

An important point to be noted is that `RowChangedEvent` is raised immediately when Row.Store()/Feature.Store() is executed. This means that, while the edit operation is executing, when the execution reaches the point when Row.Store is called, the execution control will be transferred immediately to the event handlers registered with the editor for RowChangedEvent before the next statement in the edit operation is executed. Effectively, even the event handler code is being executed in the transactional scope, and all the changes made to the datastore in the handler will also be rolled back if the edit operation is aborted. The same is true for `RowCreatedEvent` and `RowDeletedEvent`.

You can also abort an edit operation from within the event handler. The parameter on Subscribe is of type `EditEventArgs`, which has a `CancelEdit("errormessage")` method. This is equivalent to calling Abort on the EditOperation. 

The following are a few things to keep in mind:

* Do not dispose of the row obtained from RowChangedEventArgs/RowCreatedEventArgs/RowDeletedEventArgs. The same row could be used for calling more than one event handler.
* The subscription must be performed on the MCT within `QueuedTask.Run()`. In the previous example, the Subscribe call is wrapped in QueuedTask.Run, but the actual code of the event handler is not. This is because the event handler will always be invoked on the MCT.
* It is advisable to unsubscribe at an appropriate point in the code using the subscription token obtained when Subscribe is called.

