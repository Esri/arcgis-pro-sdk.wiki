```project
Language:      C# and Visual Basic
Subject:       Editing
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/27/2017
ArcGIS Pro:    2.1
Visual Studio: 2015, 2017
```

This ProGuide demonstrates how to build tools for modifying annotation features. Two tools will be discussed; the first map tool illustrates how to modify the baseline geometry of an annotation feature. (The baseline geometry of an annotation feature is the geometry which the annotation text sits on). The second map tool illustrates how to modify text attributes of an annotation feature. 

The code used in this ProGuide can be found at [Anno Tools Sample](https://github.com/ArcGIS/arcgis-pro-sdk-community-samples/tree/master/Editing/AnnoTools).

The accompanying [ProGuide Annotation Construction Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Construction-Tools) demonstrates how to build tools for creating annotation features. 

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

This guide and the accompanying [ProGuide Annotation Construction Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Construction-Tools) will give examples of building construction and editing tools that cover some of the concepts discussed above. 

 -->


**Prerequisites**

* Download and install the sample data required for this guide as instructed in [ArcGIS Pro SDK Community Samples Releases](https://github.com/Esri/arcgis-pro-sdk-community-samples/releases).  
* If you previously completed the [ProGuide Annotation Construction Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Construction-Tools) open the AnnoTools project in Visual Studio.  Otherwise create a new ArcGIS Pro Module Add-in, and name the project AnnoTools. If you are not familiar with the ArcGIS Pro SDK, you can follow the steps in the [ProGuide Build your first add-in](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Build-Your-First-Add-in) to get started.


**Step 1**

This map tool demonstrates how to modify the baseline geometry of an annotation feature.  Remember that the shape of an annotation feature is always a polygon; the bounding box of the annotation text and is maintained by the application software. Instead, it is the baseline geometry of the annotation text that is modified by developers.  At ArcGIS Pro 2.1 the only way to access this baseline geometry is via the `AnnotationFeature` and it's `CIMTextGraphic`.

The `EditOperation.Callback` method is the principal pattern for updating annotation features.  However, because this tool is only updating the geometry of the CIMTextGraphic it is possible to use the `EditOperation.Modify` method.  The second map tool later in this guide will illustrate how to use the EditOperation.Callback pattern for updating the text attributes of an annotation feature. 

Add a new ArcGIS Pro Add-ins | ArcGIS Pro Map Tool item to the add-in project, and name the item AnnoModifyGeometry. Modify the Config.daml file tool item as follows:
* Change the caption to "Modify Geometry"
* Change the tool heading to "Modify Anno Geometry" and the ToolTip text to "Click and drag over annotation features to modify their geometry." 

```xml
  <tool id="AnnoTools_AnnoModifyGeometry" caption="Modify Geometry" 
        className="AnnoModifyGeometry" 
        loadOnClick="true" condition="esri_mapping_mapPane"
        smallImage="Images\GenericButtonRed16.png" largeImage="Images\GenericButtonRed32.png" >
      <tooltip heading="Modify Anno Geometry">Click and drag over annotation features to modify their geometry.<disabledText /></tooltip>
  </tool>
```

**Step 2**

Open the AnnoModifyGeometry.cs file and review the code. The constructor sets up the map tool to sketch a rectangle on the map. There are also two methods stubbed out by default;  **OnToolActivateAsync** and **OnSketchCompleteAsync**.  We will be modifying the **OnSketchCompleteAsync** method to retrieve the annotation features that intersect the sketch geometry, obtain their baseline geometry, rotate the geometry 90 degrees and modify the features with the rotated geometry.  

First, retrieve the annotation features intersecting the sketch using the [MapView.GetFeatures](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11956.html) method. Refine the features returned to be only features from annotation layers using the [AnnotationLayer](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11366.html) class. Iterate through the remaining features. The following code accomplishes this. 


```cs
  // execute on the MCT
  return QueuedTask.Run(() =>
  {

    // find features under the sketch 
    var features = MapView.Active.GetFeatures(geometry);
    if (features.Count == 0)
      return false;

    EditOperation op = null;

    // for each layer in the features retrieved
    foreach (var layer in features.Keys)
    {
      // is it an anno layer?
      if (!(layer is AnnotationLayer))
        continue;

      // are there features?
      var featOids = features[layer];
      if (featOids.Count == 0)
        continue;

      foreach (var oid in featOids)
      {
        ...
      }
    }
  });
```

**Step 3**

Now the results have been restricted to annotation layers, the individual [AnnotationFeature](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17399.html) objects and their CIMTextGraphic need to be obtained in order to retrieve the text baseline geometry. Achieve this using the [BasicFeatureLayer.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11391.html) using the objectID of the feature; this method uses a recycling cursor.  It is acceptable to use this method in this situation because we are only retrieving the geometry rather than updating it directly. For each cursor result from the search, cast it to an `ArcGIS.Core.Data.Mapping.AnnotationFeature` object. Use the [GetGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17405.html) method to obtain the CIMTextGraphic object of the annotation feature, followed by the Shape property to retrieve the CIMTextGraphic geometry.  Review the following code which achieves this. Copy it to the interior of the `for loop`.

```cs
       Geometry textGraphicGeometry = null;

       // query for each feature
       QueryFilter qf = new QueryFilter();
       qf.WhereClause = "OBJECTID = " + oid.ToString();

       // use BasicFeatureLayer.Search 
       using (var rowCursor = layer.Search(qf))
       {
         rowCursor.MoveNext();
         if (rowCursor.Current != null)
         {
           // cast to AnnotationFeature
           ArcGIS.Core.Data.Mapping.AnnotationFeature annoFeature = rowCursor.Current as ArcGIS.Core.Data.Mapping.AnnotationFeature;
           if (annoFeature != null)
           {                  
             // get the graphic
             var graphic = annoFeature.GetGraphic();
             // cast to a CIMTextGraphic
             var textGraphic = graphic as CIMTextGraphic;
             // get the shape
             textGraphicGeometry = textGraphic.Shape;
           }
         }
       }
```

**Step 4**

If the geometry retrieved is a polyline, rotate it 90 degrees around it's centroid using the [GeometryEngine.Instance.Centroid](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic15515.html) and [GeometryEngine.Instance.Rotate](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic15587.html) methods.

```cs
       // if cimTextGraphic geometry is not a polyline, ignore
       Polyline baseLine = textGraphicGeometry as Polyline;
       if (baseLine = null)
         continue;

       // rotate the baseline 90 degrees
       var origin = GeometryEngine.Instance.Centroid(baseLine);
       Geometry rotatedBaseline = GeometryEngine.Instance.Rotate(baseLine, origin, System.Math.PI / 2);
```


**Step 5**

Next create the edit operation and call the Modify method.  In the same way that calling Modify for a normal point, line or polygon feature updates it's shape, calling Modify for an annotation feature and passing the rotated geometry will cause the CIMTextGraphic geometry of the feature to be updated. 

```cs
       // create the edit operation
       if (op == null)
       {
         op = new EditOperation();
         op.Name = "Update annotation baseline";
         op.SelectModifiedFeatures = true;
         op.SelectNewFeatures = false;
       }

       op.Modify(layer, oid, rotatedBaseline);
```

As an alternative the EditOperation.Modify method which uses a Dictionary of values could be used. 

```cs
       Dictionary<string, object> newAtts = new Dictionary<string, object>();
       newAtts.Add("SHAPE", rotatedBaseline);
       op.Modify(layer, oid, newAtts);
```

Do **not** use the EditOperation.Modify method which uses the inspector object. Accessing or updating the Shape of the Inspector object will always reference the annotation polygon geometry. 

Finally after iterating through all the features returned from `MapView.Active.GetFeatures` execute the edit operation.

```cs
   // execute the operation
   if ((op != null) && !op.IsEmpty)
     return op.Execute();
   return
     false;
```

The entire OnSketchCompleteAsync method should look like the following

```cs
protected override Task<bool> OnSketchCompleteAsync(Geometry geometry)
{
  // execute on the MCT
  return QueuedTask.Run(() =>
  {
    // find features under the sketch 
    var features = MapView.Active.GetFeatures(geometry);
    if (features.Count == 0)
      return false;

    EditOperation op = null;

    // for each layer in the features retrieved
    foreach (var layer in features.Keys)
    {
      // is it an anno layer?
      if (!(layer is AnnotationLayer))
        continue;

      // are there features?
      var featOids = features[layer];
      if (featOids.Count == 0)
        continue;

      foreach (var oid in featOids)
      {
        // Remember - the shape of an annotation feature is a polygon; the 
        //     bounding box of the annotation text. We need to update the 
        //     CIMTextGraphic geometry.  Use the GetGraphic method from the 
        //     AnnotationFeature to obtain the CIMTextGraphic. 

        Geometry textGraphicGeometry = null;

        // query for each feature
        QueryFilter qf = new QueryFilter();
        qf.WhereClause = "OBJECTID = " + oid.ToString();
        using (var rowCursor = layer.Search(qf))
        {
          rowCursor.MoveNext();
          if (rowCursor.Current != null)
          {
            ArcGIS.Core.Data.Mapping.AnnotationFeature annoFeature = rowCursor.Current as ArcGIS.Core.Data.Mapping.AnnotationFeature;
            if (annoFeature != null)
            {                  
              var graphic = annoFeature.GetGraphic();
              // cast to a CIMTextGraphic
              var textGraphic = graphic as CIMTextGraphic;
              // get the shape
              textGraphicGeometry = textGraphic.Shape;
            }
          }
        }

        // if cimTextGraphic geometry is not a polyline, ignore
        Polyline baseLine = textGraphicGeometry as Polyline;
        if (baseLine == null)
           continue;

        // rotate the baseline 90 degrees
        var origin = GeometryEngine.Instance.Centroid(baseLine);
        Geometry rotatedBaseline = GeometryEngine.Instance.Rotate(baseLine, origin, System.Math.PI / 2);

        // create the edit operation
        if (op == null)
        {
          op = new EditOperation();
          op.Name = "Update annotation baseline";
          op.SelectModifiedFeatures = true;
          op.SelectNewFeatures = false;
        }

        op.Modify(layer, oid, rotatedBaseline);

        // OR 
        // use the Dictionary methodology

        //Dictionary<string, object> newAtts = new Dictionary<string, object>();
        //newAtts.Add("SHAPE", rotatedBaseline);
        //op.Modify(layer, oid, newAtts);

        // OR
        // use the pattern in AnnoModifySymbol (EditOperation.Callback)

      }
    }

    // execute the operation
    if ((op != null) && !op.IsEmpty)
      return op.Execute();
    return
      false;

  });
}
```

**Step 6**

Build the sample and fix any compile errors. Debug the add-in and start ArcGIS Pro. Open the SampleAnno.aprx project. Validate the UI by activating the Add-In tab. 

![annoModifyGeometry](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Editing/AnnoModifyGeometry.png "Modify Annotation Geometry Tool")

Activate the tool and drag a rectangle on the map around one or more of the annotation features. Verify that the annotation text is rotated 90 degrees.  

In Visual Studio, add a breakpoint in the **OnSketchCompleteAsync** method after the CIMTextGraphic is retrieved.  

```cs
    var textGraphic = graphic as CIMTextGraphic;
    // get the shape
    textGraphicGeometry = textGraphic.Shape;       <-- add breakpoint here
```

Run the tool again and investigate the xml of the textGraphic object using the `textGraphic.ToXml()` method in a watch variable.  Note the numerous properties available to alter in the CIM object.  We will explore this further in the second map tool of this guide.  

Stop debugging and return to Visual Studio. 


**Step 7**

The second map tool in this ProGuide will demonstrate how to update text attributes of an annotation feature.  The recommended pattern to modify text attributes is to use the `EditOperation.Callback` method to update the CIMTextGraphic object of the annotation feature.  Because the CIMTextGraphic object is being updated directly, it also requires a non-recycling cursor result from a search.  This is achieved using the [Table.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) method. 

Add a new ArcGIS Pro Add-ins | ArcGIS Pro Map Tool item to the add-in project, and name the item AnnoModifySymbol. Modify the Config.daml file tool item as follows:
* Change the caption to "Modify Symbol"
* Change the tool heading to "Modify Anno Symbol" and the ToolTip text to "Click and drag over annotation features to modify their text and symbol." 

```xml
  <tool id="AnnoTools_AnnoModifySymbol" caption="Modify Symbol" 
        className="AnnoModifySymbol" 
        loadOnClick="true" condition="esri_mapping_mapPane"
        smallImage="Images\GenericButtonRed16.png" largeImage="Images\GenericButtonRed32.png" >
      <tooltip heading="Modify Anno Symbol">Click and drag over annotation features to modify their text and symbol.<disabledText /></tooltip>
  </tool>
```

Compile the add-in. Debug and start ArcGIS Pro.  Open the SampleAnno.aprx project. Validate the UI by activating the Add-In tab.  You should now see two tools on the ribbon.

![annoModifySymbol](http://Esri.github.io/arcgis-pro-sdk/images/ProGuide_Editing/AnnoModifySymbol.png "Modify Annotation Symbol Tool")

Close ArcGIS Pro and return to Visual Studio.

**Step 8**

Open the AnnoModifySymbol.cs file in Visual Studio.  Examine the code.  As per the previous map tool all updates will be made in the **OnSketchCompleteAsync** method.  Replace the contents of the method with the following code. 

```cs
  // execute on the MCT
  return QueuedTask.Run(() =>
  {
    // find features under the sketch 
    var features = MapView.Active.GetFeatures(geometry);
    if (features.Count == 0)
      return false;

    EditOperation op = null;
    foreach (var annoLayer in features.Keys)
    {
      // is it an anno layer?
      if (!(annoLayer is AnnotationLayer))
        continue;

      // are there features?
      var featOids = features[annoLayer];
      if (featOids.Count == 0)
        continue;

      foreach (var oid in featOids)
      {
         .....
      }
    }

    // execute the operation
    if ((op != null) && !op.IsEmpty)
      return op.Execute();
    return
      false;
  });

```

This should look familiar to you from the previous map tool as we are doing exactly the same thing; finding the annotation features under the sketch.  The contents of the `for loop` will be a little different as we will be using the EditOperation.Callback method. Add the following to the interior of the loop

```cs
        // create the edit operation
        if (op == null)
        {
          op = new EditOperation();
          op.Name = "Update annotation symbol";
          op.SelectModifiedFeatures = true;
          op.SelectNewFeatures = false;
        }

        // use the callback method
        op.Callback(context =>
        {
           .....
        }, annoLayer.GetTable());
```


**Step 9**

We require a non-recycling cursor via the [Table.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html) method to update the CIMTextGraphic. Cast each of the search results to an [AnnotationFeature](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17399.html) and then use the [GetGraphic](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17405.html) method to retrieve the CIMTextGraphic.

```cs
          // find the feature
          QueryFilter qf = new QueryFilter();
          qf.WhereClause = "OBJECTID = " + oid.ToString();

          // use the table
          using (var table = annoLayer.GetTable())
          {
            // make sure you use a non-recycling cursor
            using (var rowCursor = table.Search(qf, false))
            {
              rowCursor.MoveNext();
              if (rowCursor.Current != null)
              {
                // cast to an AnnotationFeature
                ArcGIS.Core.Data.Mapping.AnnotationFeature annoFeature = rowCursor.Current as ArcGIS.Core.Data.Mapping.AnnotationFeature;
                if (annoFeature != null)
                {
                  // get the CIMTextGraphic
                  var textGraphic = annoFeature.GetGraphic() as CIMTextGraphic;

                  ....
                }
              }
            }
          }
```

Once the CIMTextGraphic is retrieved, update the required attributes. In this scenario change the text to "Hello World" and the symbol color to Red.  Because the CIMSymbol has been modified, a new CIMSymbolReference is required. Use the [SetGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17409.html) method on the annotation feature to set the feature with the modified CIMTextGraphic, [Store](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7606.html) to commit the change and invalidate the context to refresh the display cache.  Because the symbol color has been altered, the symbol is now referred to as 'bloated';  that is the symbol color now needs to be stored because it is different from the color of the symbol referenced in the SymbolID field. 

```cs
                  if (textGraphic != null)
                  {
                    // change the text 
                    textGraphic.Text = "Hello World";
                                                 
                    // get the symbol reference
                    var cimSymbolReference = textGraphic.Symbol;
                    // get the symbol
                    var cimSymbol = cimSymbolReference.Symbol;

                    // change the color to red
                    cimSymbol.SetColor(ColorFactory.Instance.RedRGB);

                    // update the symbol
                    textGraphic.Symbol = cimSymbol.MakeSymbolReference();

                    // update the graphic
                    annoFeature.SetGraphic(textGraphic);

                    // store
                    annoFeature.Store();

                    // refresh the cache
                    context.Invalidate(annoFeature);
                  }
```

The entire OnSketchCompleteAsync method should look like the following

```cs
protected override Task<bool> OnSketchCompleteAsync(Geometry geometry)
{
  // execute on the MCT
  return QueuedTask.Run(() =>
  {
    // find features under the sketch 
    var features = MapView.Active.GetFeatures(geometry);
    if (features.Count == 0)
      return false;

    EditOperation op = null;
    foreach (var annoLayer in features.Keys)
    {
      // is it an anno layer?
      if (!(annoLayer is AnnotationLayer))
        continue;

      // are there features?
      var featOids = features[annoLayer];
      if (featOids.Count == 0)
        continue;

      // for each feature
      foreach (var oid in featOids)
      {
        // create the edit operation
        if (op == null)
        {
          op = new EditOperation();
          op.Name = "Update annotation symbol";
          op.SelectModifiedFeatures = true;
          op.SelectNewFeatures = false;
        }

        // use the callback method
        op.Callback(context =>
        {
          // find the feature
          QueryFilter qf = new QueryFilter();
          qf.WhereClause = "OBJECTID = " + oid.ToString();

          // use the table
          using (var table = annoLayer.GetTable())
          {
            // make sure you use a non-recycling cursor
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

                    // change the color to red
                    cimSymbol.SetColor(ColorFactory.Instance.RedRGB);

                    // update the symbol
                    textGraphic.Symbol = cimSymbol.MakeSymbolReference();

                    // update the graphic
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
            
      }
    }

    // execute the operation
    if ((op != null) && !op.IsEmpty)
      return op.Execute();
    return
      false;
  });
}

```

**Step 10**

Build the sample and fix any compile errors. Debug the add-in and start ArcGIS Pro. Open the SampleAnno.aprx project. Activate the Modify Anno Symbol tool and drag a rectangle on the map around one or more of the annotation features. Verify that the annotation text is altered and the symbol color changes to red.

In Visual Studio, add a breakpoint in the OnSketchCompleteAsync method after the CIMTextGraphic is retrieved.

```cs
     // get the CIMTextGraphic
     var textGraphic = annoFeature.GetGraphic() as CIMTextGraphic;
     if (textGraphic != null)     <-- add breakpoint here
```

Run the tool again and when the breakpoint hits, explore other properties you might wish to alter.  Further investigation and code modifications are left to the developer. 

Stop debugging and return to Visual Studio.


The [Anno Tools Sample](https://github.com/ArcGIS/arcgis-pro-sdk-community-samples/tree/master/Editing/AnnoTools) illustrating this ProGuide contains additional tools demonstrating how to add leader lines and callouts to the CIMTextGraphic.  