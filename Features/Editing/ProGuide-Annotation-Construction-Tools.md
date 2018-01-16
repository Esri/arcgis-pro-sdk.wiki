```project
Language:      C# and Visual Basic
Subject:       Editing
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/01/2017
ArcGIS Pro:    2.1
Visual Studio: 2015, 2017
```

This ProGuide demonstrates how to build tools for creating annotation features.  The code used to illustrate this guide can be found at [Anno Tools Sample](https://github.com/ArcGIS/arcgis-pro-sdk-community-samples/tree/master/Editing/AnnoTools).

The accompanying [ProGuide Annotation Editing Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Editing-Tools) demonstrates how to build tools for modifying annotation features. 

<!--
### Annotation Overview

Annotation features differ from other geodatabase features in a few small but fundamental ways.  It is important to keep these in mind when developing custom annotation editing tools. 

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

The final concept specific to annotation feature classes is the label and symbol classes defined at the feature class level. Each annotation feature class has a set of label and symbol classes associated with it.  Label classes are synonymous with annotation classes in ArcGIS 10x.  A label class contains properties that determine how a subset of annotation in the feature class displays, specifically the default symbology applied when creating new annotation. 

For example, if you have an annotation feature class for cities, you could have label classes of varying text sizes and scale ranges for small, medium, and large cities—all managed within a single annotation feature class. Label classes save you from having to define and maintain multiple annotation feature classes.

An annotation feature class also contains a collection of one or more text symbols that you define. Every time you create a new annotation feature, you assign it one of these predefined symbols. The symbol contains properties that describe how the annotation feature is drawn, such as font, size, and color. For example, if you have annotation for small, medium, and large cities, create three text symbols of varying font sizes to assign to the annotation. Because the annotation feature stores the symbol ID of the predefined symbol rather than each individual symbol property, ArcGIS is able to reduce storage requirements and maximize display and query performance. Committing to a limited list of symbols can help you promote standards for any new annotation features you create.

You can retrieve the label and symbol classes for an annotation feature class by accessing the CIM definition of the feature class.  This can be achieved using code similar to the following 

```cs
   // must be executed on the MCT - wrap in a QueuedTask.Run

   // get the anno layer
   AnnotationLayer annoLayer = CurrentTemplate.Layer as AnnotationLayer;
   if (annoLayer == null)
     return false;

   // get the anno feature class
   var fc = annoLayer.GetFeatureClass() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClass;
   if (fc == null)
     return false;

   // get the featureclass CIM definition which contains the labels, symbols
   var cimDefinition = fc.GetDefinition() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClassDefinition;
   var labels = cimDefinition.GetLabelClassCollection();
   var symbols = cimDefinition.GetSymbolCollection();
```

You can use values in these collections to set the AnnotationClassID and SymbolID fields when creating new annotation features if required.

Of course, over time, you may discover that the text symbols you created do not contain the properties you need for one or more annotation features. For example, you may require a smaller font size to fit annotation into a congested area. One approach is to create a new text symbol with the new properties, then assign the new text symbol to the annotation features.  However, creating a new symbol for every unique set of properties you require could result in a long list of symbols that is difficult to work with. Instead ArcGIS Pro allows you to modify symbol properties on a feature-by-feature basis. When editing, you can select annotation and change any symbol property for that annotation.

Editing certain symbol properties on a feature-by-feature basis causes annotation to lose its reference to its associated text symbol in the collection. When this happens, the annotation feature stores individual symbol properties and the symbol is referred to as 'bloated'. 

This guide and the accompanying [ProGuide Annotation Editing Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Editing-Tools) will give examples of building construction and editing tools that cover some of the concepts discussed above. 
 -->


**Prerequisites**

* Download and install the sample data required for this guide as instructed in [ArcGIS Pro SDK Community Samples Releases](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases).  
* Create a new ArcGIS Pro Module Add-in, and name the project AnnoTools. If you are not familiar with the ArcGIS Pro SDK, you can follow the steps in the [ProGuide Build your first add-in](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to get started.


**Step 1**

Add a new ArcGIS Pro Add-ins | ArcGIS Pro Construction Tool item to the add-in project, and name the item AnnoSimpleConstructionTool. Modify the Config.daml file tool item as follows:
* Change the caption to "Simple Anno Tool (Template)"
* Change the tool heading to "Simple Anno Tool (Template)" and the ToolTip text to "Simple Anno Construction Tool." 

**Step 2**

By default, construction tools created with the Visual Studio template are assigned to the `esri_editing_construction_point` category meaning point features will be created. You can see this in the Config.daml file by looking at the **categoryRefID** attribute.

```xml
  <tool id="AnnoTools_AnnoSimpleConstructionTool" caption="Simple Anno Tool (Template)"
        categoryRefID="esri_editing_construction_point" 
        className="AnnoSimpleConstructionTool" 
        loadOnClick="true" 
        smallImage="Images\GenericButtonRed16.png" largeImage="Images\GenericButtonRed32.png">
     <tooltip heading="Simple Anno Tool (Template)">Simple Anno Construction Tool<disabledText /></tooltip>
  </tool>
```

Modify this attribute to `esri_editing_construction_annotation` to signify that this tool will create annotation features.

**Step 3**

Open the AnnoSimpleConstructionTool.cs file and review the code. 

```cs
public AnnoSimpleConstructionTool()
{
  IsSketchTool = true;
  UseSnapping = true;
  // set the sketch type to point
  SketchType = SketchGeometryType.Point;
}

/// <summary>
/// Called when the sketch finishes. This is where we will create the edit  operation and then execute it.
/// </summary>
/// <param name="geometry">The geometry created by the sketch.</param>
/// <returns>A Task returning a Boolean indicating if the sketch complete event was successfully handled.</returns>
protected override Task<bool> OnSketchCompleteAsync(Geometry geometry)
{
  if (CurrentTemplate == null || geometry == null)
    return Task.FromResult(false); 

  // Create an edit operation
  var createOperation = new EditOperation();
  createOperation.Name = string.Format("Create {0}", CurrentTemplate.Layer.Name);
  createOperation.SelectNewFeatures = true;

  // pass the point geometry to the Create method
  createOperation.Create(CurrentTemplate, geometry);

  // Execute the operation
  return createOperation.ExecuteAsync();
}
```

This is the standard code generated by the Visual Studio template for any construction tool regardless of feature class type. The constructor sets up the construction tool to have a SketchType of Point.  The OnSketchCompleteAsync method creates a feature with the attribute values defined by the CurrentTemplate and the geometry returned from the sketch, wrapped in an EditOperation.  Annotation construction tools differ from construction tools for other feature class types in only one way; the geometry passed to the `EditOperation.Create` method is the geometry of the CIMTextGraphic, rather than the geometry of the feature. 

In this construction tool, we will continue to use a SketchType of Point and pass a point geometry to the Create method, thus our annotation features will have a CIMTextGraphic shape of type point. (Remember that the annotation feature itself has a shape of type polygon.)

**Step 4**

Build the sample. Debug the add-in and start ArcGIS Pro.  Open the SampleAnno.aprx project.  Validate the UI by activating an annotation template. 

![simpleAnnoTool](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Editing/SimpleAnnoTool.png "Simple Annotation Construction Tool")

Select the new construction tool and create some annotation features by digitizing points. Verify that the annotation text is orientated in a horizontal manner. Also note that the feature is created with the default text string of 'Text' and other attributes of the template including SymbolID.  

Consider opening the template properties (right click on the template in the Create Features dock pane and choose Properties) and modifying some of the text attributes under the Annotation tab such as horizontal alignment, font size, font color or text string. Modifying individual text attributes allows you to customize the template symbol independently of modifying the symbol at the feature class definition level. There is only 1 symbol defined for the annotation feature class in this project so do not change the SymbolID of the template.  Create some more features and verify that the symbol of your new annotation features match the text attributes of the template.  

When finished, close ArcGIS Pro and return to your Visual Studio solution. 


**Step 5**

In Visual Studio, add another ArcGIS Pro Add-ins | ArcGIS Pro Construction Tool item to the add-in project and call it AnnoAdvancedConstructionTool.  We will modify the default implementation of this tool to create annotation features using a two point line and a set of Dictionary values. 

Update the Config.daml file so that it looks like below (changing the categoryRefID and tooltip attributes).

```xml
   <tool id="AnnoTools_AnnoAdvancedConstructionTool" caption="Advanced Anno Tool" 
         categoryRefID="esri_editing_construction_annotation" 
         className="AnnoAdvancedConstructionTool" 
         loadOnClick="true" 
         smallImage="Images\GenericButtonRed16.png" largeImage="Images\GenericButtonRed32.png">
     <tooltip heading="Advanced Anno Tool (Dictionary)">Advanced Anno Construction Tool<disabledText /></tooltip>
   </tool>
```

**Step 6**

Open the AnnoAdvancedConstructionTool.cs file. In the constructor, change the SketchType of the construction tool to be of type Line. 

```cs
    public AnnoAdvancedConstructionTool()
    {
      IsSketchTool = true;
      UseSnapping = true;
      // set the sketch type to line
      SketchType = SketchGeometryType.Line;
    }
```

Next, override the OnSketchModifiedAsync method of the tool to force the sketch to finish when two points have been digitized. This is achieved by retrieving the current sketch geometry using the MapTool **GetCurrentSketchAsync** method, casting the geometry to a Polyline and interrogating the number of points. If there are 2 points digitized, call the MapTools  **FinishSketchAsync** method.

Add the following code to the AnnoAdvancedConstructionTool class.

```cs
protected override async Task<bool> OnSketchModifiedAsync()
{
   // restrict the sketch to a 2 point line
   bool finish = await QueuedTask.Run(async () =>
   {
     // get the current sketch
     var geometry = await base.GetCurrentSketchAsync();
     // cast to a polyline
     var geom = geometry as ArcGIS.Core.Geometry.Polyline;
     // check the point count
     return geom?.PointCount >= 2;
   });

   // call FinishSketchAsync if we have 2 points
   if (finish)
     finish = await base.FinishSketchAsync();

   return finish;
}
```

Build the sample. Debug the add-in and start ArcGIS Pro. Open the SampleAnno.aprx project. Activate an annotation template and ensure that the additional construction tool exists. Activate the Advanced Construction tool and verify that the sketch completes after digitizing two points.

![AdvancedAnnoTool](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Editing/AdvancedAnnoConstructionTool.png "Advanced Annotation Construction Tool")


**Step 7**

The final step is to modify the **OnSketchCompleteAsync** method. Rather than using the default implementation, use the [EditOeration.Create](http://pro.arcgis.com/en/pro-app/sdk/api-reference/topic9505.html) method which uses a dictionary of field values.  In this example we will supply 4 field values; AnnotationClassID, SymbolID, TextString and Shape. 

In order to supply AnnotationClassID and SymbolID values, the valid labels and symbols for the annotation feature class need to be determined.  The label and symbol collections can be retrieved by accessing the CIM definition of the annotation feature class.  The following code illustrates this

```cs
   // get the anno layer
   AnnotationLayer annoLayer = CurrentTemplate.Layer as AnnotationLayer;
   if (annoLayer == null)
     return false;

   // get the anno feature class
   var fc = annoLayer.GetFeatureClass() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClass;
   if (fc == null)
     return false;

   // get the featureclass CIM definition which contains the labels, symbols
   var cimDefinition = fc.GetDefinition() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClassDefinition;
   var labels = cimDefinition.GetLabelClassCollection();
   var symbols = cimDefinition.GetSymbolCollection();

   // make sure there are labels, symbols
   if ((labels.Count == 0) || (symbols.Count == 0))
     return false;
```

Find the label class required.  Typically this should match a particular subtype name or some other characteristic.  Each label class has an associated symbol. Assign the label identifier and symbol identifiers to the `AnnotationClassID` and `SymbolID` fields.   This example attempts to find the label class that matches the current template name. Note this is not a very robust solution as user generated templates or templates which have been renamed will cause this to default to the first label class in the collection which may not be the expected result.  

```cs
   // find the label class required
   //   typically you would use a subtype name or some other characteristic

   // use the first label class
   var label = labels[0];
   if (labels.Count > 1)
   {
     // find a label class based on template name 
     foreach (var LabelClass in labels)
     {
       if (LabelClass.Name == CurrentTemplate.Name)
       {
         label = LabelClass;
         break;
       }
     }
   }

   // each label has a textSymbol
   // the symbolName *should* be the symbolID to be used
   var symbolName = label.TextSymbol.SymbolName;
   int symbolID = -1;
   if (!int.TryParse(symbolName, out symbolID))
   {
     // int.TryParse fails - attempt to find the symbolName in the symbol collection
     foreach (var symbol in symbols)
     {
       if (symbol.Name == symbolName)
       {
         symbolID = symbol.ID;
         break;
       }
     }
   }
   // no symbol?
   if (symbolID == -1)
     return false;

   // use a dictionary to set values
   Dictionary<string, object> values = new Dictionary<string, object>();

   // AnnotationClassID, SymbolID and Shape are the bare minimum for an annotation feature

   // set the SymbolID 
   values.Add("SymbolID", symbolID);
   // set the AnnotationClassID
   values.Add("AnnotationClassID", label.ID); 
```

In the same manner you can assign a value to the `TextString` and `Shape` fields

```cs                                                   
   // you can also add text (if the field exists)
   // if you don't set text then the feature has the default value of 'Text'
   int idxField = cimDefinition.FindField("TextString");
   if (idxField != -1)
     values.Add("TextString", "My annotation feature");

   // set the geometry to be the sketched line
   // when creating annotation features the shape to be passed in the create 
   //     operation is the CIMTextGraphic shape
   values["SHAPE"] = geometry;
```

Finally create the EditOperation class, and execute the feature creation.

```cs
   // Create an edit operation
   var createOperation = new EditOperation();
   createOperation.Name = string.Format("Create {0}", CurrentTemplate.Layer.Name);
   createOperation.SelectNewFeatures = true;

   // create and execute
   createOperation.Create(CurrentTemplate.Layer, values);
   return createOperation.Execut();
```

So the complete OnSketchCompleteAsync method looks like below. 

```cs
/// <summary>
/// Called when the sketch finishes. This is where we will create the edit operation and then execute it.
/// </summary>
/// <param name="geometry">The geometry created by the sketch.</param>
/// <returns>A Task returning a Boolean indicating if the sketch complete event was successfully handled.</returns>
protected override async Task<bool> OnSketchCompleteAsync(Geometry geometry)
{
  if (CurrentTemplate == null || geometry == null)
    return false;

  bool result = await QueuedTask.Run(() =>
  {
    // get the anno layer
    AnnotationLayer annoLayer = CurrentTemplate.Layer as AnnotationLayer;
    if (annoLayer == null)
      return false;

    // get the anno feature class
    var fc = annoLayer.GetFeatureClass() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClass;
    if (fc == null)
      return false;

    // get the featureclass CIM definition which contains the labels, symbols
    var cimDefinition = fc.GetDefinition() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClassDefinition;
    var labels = cimDefinition.GetLabelClassCollection();
    var symbols = cimDefinition.GetSymbolCollection();

   // make sure there are labels, symbols
   if ((labels.Count == 0) || (symbols.Count == 0))
     return false;

   // find the label class required
   //   typically you would use a subtype name or some other characteristic

   // use the first label class
   var label = labels[0];
   if (labels.Count > 1)
   {
     // find a label class based on template name 
     foreach (var LabelClass in labels)
     {
       if (LabelClass.Name == CurrentTemplate.Name)
       {
         label = LabelClass;
         break;
       }
     }
   }

   // each label has a textSymbol
   // the symbolName *should* be the symbolID to be used
   var symbolName = label.TextSymbol.SymbolName;
   int symbolID = -1;
   if (!int.TryParse(symbolName, out symbolID))
   {
     // int.TryParse fails - attempt to find the symbolName in the symbol collection
     foreach (var symbol in symbols)
     {
       if (symbol.Name == symbolName)
       {
         symbolID = symbol.ID;
         break;
       }
     }
   }
   // no symbol?
   if (symbolID == -1)
     return false;

   // use a dictionary to set values
   Dictionary<string, object> values = new Dictionary<string, object>();

   // AnnotationClassID, SymbolID and Shape are the bare minimum for an annotation feature

   // set the SymbolID 
   values.Add("SymbolID", symbolID);
   // set the AnnotationClassID
   values.Add("AnnotationClassID", label.ID);      

    // you can also add text (if the field exists)
    // if you don't set text then the feature has the default value of 'Text'
    int idxField = cimDefinition.FindField("");
    if (idxField != -1)
      values.Add("TextString", "My annotation feature");

    // set the geometry to be the sketched line
    // when creating annotation features the shape to be passed in the create operation is the CIMTextGraphic shape
    values["SHAPE"] = geometry;


    // Create an edit operation
    var createOperation = new EditOperation();
    createOperation.Name = string.Format("Create {0}", CurrentTemplate.Layer.Name);
    createOperation.SelectNewFeatures = true;

    // create and execute
    createOperation.Create(CurrentTemplate.Layer, values);
    return createOperation.Execute();
  });

  return result;
}
```

Build the sample. Debug the add-in and start ArcGIS Pro.  Open the SampleAnno.aprx project.  Use the second construction tool to create some new annotation features.  As the `TextString` field exists in the schema for the annotation feature class in this project you will see that the annotation text is set to 'My Annotation Feature' instead of the default 'Text'.  Note also that the orientation of your digitized line changes the angle of the annotation text of the created feature. 

Close ArcGIS Pro and return to Visual Studio.

Continue to the [ProGuide Annotation Editing Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Editing-Tools) for a walkthrough and examples of building editing tools for annotation features. 

