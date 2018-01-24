This concept document covers special considerations for authors of editing tools for annotation. This concepts document augments the overall annotation concepts covered in [ProConcepts Annotation](ProConcepts-Annotation).

ArcGIS.Core.dll

ArcGIS.Desktop.Editing.dll

```
Language:      C# and Visual Basic
Subject:       Annotation
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          1/18/2018
ArcGIS Pro:    2.1
Visual Studio: 2015, 2017
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
### In this topic

 * [Overview](#overview)
 * [Accessing the CIMTextGraphic for read-only](#accessing-the-cimtextgraphic-for-read-only)
 * [Accessing the CIMTextGraphic for read-write](#accessing-the-cimtextgraphic-for-read-write)
 * [Annotation Label and Symbol Classes](#annotation-label-and-symbol-classes)


### Overview

This concepts document augments the overall annotation concepts covered in [ProConcepts Annotation](ProConcepts-Annotation). Annotation features differ from other geodatabase features in a few small but fundamental ways.  It is important to keep these in mind when developing custom annotation editing tools. 

Firstly an annotation feature class stores polygon geometry.  This polygon is the bounding box of the text of an annotation feature.  The bounding box is calculated from the text string, font, font size, angle orientation and other text formatting attributes of the feature.  It is automatically updated by the application each time the annotation attributes are modified.  You should never need to access or modify an annotation feature's polygon shape. 

The text attributes of an annotation feature are represented as a [CIMTextGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic5720.html).  The CIMTextGraphic contains the text string, text formatting attributes (such as alignment, angle, font, color, etc), and other information (such as callouts and leader lines).  It also has a shape which represents the baseline geometry that the annotation text string sits upon.  For annotation features this CIMTextGraphic shape can be a point, polyline (typically a two point line or Bezier curve), multipoint or geometryBag.  It is this shape that you will typically interact with when developing annotation tools. For example when creating annotation features, the geometry passed to the `EditOperation.Create` method is the CIMTextGraphic geometry.

Another key concept when dealing with annotation is the annotation feature class schema. By default, annotation feature classes are created with a series of field with descriptive information about the feature and its symbolization. While these fields are created for new feature classes, not all fields are required. In ArcGIS Pro, the only fields guaranteed to exist in an annotation schema are **AnnotationClassID**, **SymbolID**, **Element**, **FeatureID** or **FeatureGlobalID** (if using a GlobalID relationship), **ZOrder** and **Status** along with the system **ObjectID** and **Shape** fields. _All other fields which store text formatting attributes (such as TextString, FontName, VerticalAlignment, HorizontalAlignment etc) are **optional**_. They are **not** guaranteed to exist (in the physical schema). Additionally, the ArcGIS Pro annotation model no longer has _Bold_ and _Italic_ fields. They have been replaced with a **FontStyle** field. When the annotation descriptive fields exist, they are kept in sync with the contents of the CIMTextGraphic of the AnnotationFeature. Updating the CIMTextGraphic will update a field in the row corresponding to the property. Likewise, updating the field value will update the CIMTextGraphic. If you update both the field and the CIMTextGraphic in one operation and they conflict, the CIMTextGraphic will take precedence. If you are writing tools that create or modify annotation features, it is essential to take these changes and important concept into account. Note: In ArcGIS Pro, optional text formatting attributes can be deleted by the user if they exist; they are no longer designated as protected or system fields.

Due to the complexities of having to cater for possible differences in the annotation schema, the recommended way to access or modify annotation features at ArcGIS Pro 2.1 is to interact with the CIMTextGraphic.  Do **not** use the Inspector object as you would with normal point, polyline or polygon features.  

Two sets of code follow - the first shows how to access an annotation feature and it's CIMTextGraphic in a read-only manner. This should be used only if you are interested in accessing the annotation attributes. The second example should be used if you are wishing to modify the CIMTextGraphic.  These are the patterns required at ArcGIS Pro 2.1.  Further work on the annotation editing API is planned for ArcGIS Pro 2.2 and additional patterns for accessing and modifying annotation attributes will be available at that time.

### Accessing the CIMTextGraphic for read-only  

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

### Accessing the CIMTextGraphic for read-write

As with standard editing, any edits to annotation features need to wrapped in an EditOperation; at ArcGIS Pro 2.1 you must use the [EditOperation.Callback](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9494.html) method when modifying the CIMTextGraphic.  This methodology also requires the use of a **non-recycling** cursor via [Table.Search](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7715.html). After the CIMTextGraphic attributes have been modified, don't forget to call [SetGraphic](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17409.html) on the annotation feature to set the feature with the updated CIMTextGraphic, [Store](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic7606.html) to commit the change and finally to invalidate the context to refresh the display cache. 

Note: The AnnotationFeatureClassDefinition [AreSymbolOverridesAllowed()](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17424.html) method can be accessed to verify if symbol overrides are _allowed_ on the given annotation feature class. If symbol override are **not** allowed, edits to the annotation text graphic via the SetGraphic method will fail with a GeodatabaseException.   Similarly the AnnotationFeatureClassDefinition [IsSymbolIDRequired()](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic17432.html) method should also be checked to determine if all symbolds must reference a symbol collection symbol.  If symbol IDs **are** required, edits to the annotation text graphic via the SetGraphic method which cause a disconnect from the symbol collection will fail with a GeodatabaseException. 

This code snippet assumes that `annoFeatureClassDef.AreSymbolOverridesAllowed()` is true and `annoFeatureClassDef.IsSymbolIDRequired()` is false.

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
       //make sure you use a non-recycling cursor so you can update
       //search is off the **table**....not the layer. 
       //You cannot get a non-recycling cursor off a layer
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
```

Note: Consider downloading the [CIM Viewer](https://github.com/esri/arcgis-pro-sdk-cim-viewer) to interactively analyze and study annotation CIMTextGraphics.

### Annotation Label and Symbol Classes

The final concept specific to annotation feature classes is the label and symbol classes defined at the feature class level. Each annotation feature class has a set of label and symbol classes associated with it.  Label classes are synonymous with annotation classes in ArcGIS 10x.  A label class can contain a query expression and placement properties (to include a labeling expression) to define how a subset of annotation in the feature class display and the default symbology to be applied when creating new annotation. 

For example, if you have an annotation feature class for cities, you could have label classes of varying text sizes and scale ranges for small, medium, and large cities—all managed within a single annotation feature class. Label classes save you from having to define and maintain multiple annotation feature classes.

An annotation feature class also contains a collection of one or more text symbols that you define. Every time you create a new annotation feature, you assign it one of these predefined symbols. The symbol contains properties that describe how the annotation feature is drawn, such as font, size, and color. For example, if you have annotation for small, medium, and large cities, create three text symbols of varying font sizes to assign to the annotation. Because the annotation feature stores the symbol ID of the predefined symbol rather than each individual symbol property, ArcGIS is able to reduce storage requirements and maximize display and query performance. Committing to a limited list of symbols can help you promote standards for any new annotation features you create.

You can retrieve the label and symbol classes for an annotation feature class by accessing its AnnotationFeatureClassDefinition.  This can be achieved using code similar to the following 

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

   // get the featureclass definition which contains the label and symbol collections
   var annoDefinition = fc.GetDefinition() as ArcGIS.Core.Data.Mapping.AnnotationFeatureClassDefinition;
   //Get the CIM definitions for the labelling and symbol identifiers
   var labels = annoDefinition.GetLabelClassCollection();
   var symbols = annoDefinition.GetSymbolCollection();
```

You can use values in these collections to set the AnnotationClassID and SymbolID fields when creating new annotation features if required.

Of course, over time, you may discover that the text symbols you created do not contain the properties you need for one or more annotation features. For example, you may require a smaller font size to fit annotation into a congested area. One approach is to create a new text symbol with the new properties, then assign the new text symbol to the annotation features.  However, creating a new symbol for every unique set of properties you require could result in a long list of symbols that is difficult to work with. 

Instead ArcGIS Pro allows you to modify symbol properties on a feature-by-feature basis. When editing, you can select annotation and change any symbol property for that annotation. The AnnotationFeature manages these overrides by comparing edits made to the CIMTextGraphic's symbol to the symbol referenced. If the feature can be stored with overrides, it will be. This allows for CIMTextSymbol properties to be freely changed without worrying about storage implications. If the overrides cannot be stored separately, the CIMTextGraphic will be disconnected from the symbol collection and the annotation feature will store the entire CIMTextSymbol. When this happens, the symbol is referred to as 'bloated'. 
Note that AnnotationFeatureClassDefinition properties can designate that overrides are not allowed or that all symbols must reference a symbol collection symbol. If those properties are set and edits are made that violate those constraints, the edits will be rejected. (The AnnotationFeature SetGraphic call will throw a GeodatabaseException.)

The [ProGuide Annotation Construction Tools](ProGuide-Annotation-Construction-Tools) and [ProGuide Annotation Editing Tools](https://github.com/ArcGIS/arcgis-pro-sdk/wiki/ProGuide-Annotation-Editing-Tools) give examples of building construction and editing tools using the concepts discussed above. Refer [ProConcepts Annotation](ProConcepts-Annotation) to for general reference information on Annotation.




