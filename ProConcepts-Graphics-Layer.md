Graphics layers are layers that act as containers for graphic elements - points, lines, polygons, text, or images - that can be added to a map. Graphics elements provide a way to include simple annotations on a map or layout that highlight particular areas or points of interest. 

```
Language:      C#
Subject:       Map Authoring
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          5/26/2020
ArcGIS Pro:    2.6
Visual Studio: 2017, 2019
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 *[Background](#background)


## Background

[Graphics layers](https://pro.arcgis.com/en/pro-app/help/mapping/layer-properties/graphics-layers.htm) are a special kind of layer designed to work with [graphic elements](https://pro.arcgis.com/en/pro-app/help/mapping/layer-properties/work-with-graphic-elements-in-a-map.htm). Graphics elements can contain a geometry or a picture and provide a way to include a simple annotation or highlight on a given map. Graphics elements can be used to visualize a map _without_ the need to create features. Graphics elements derive from [ArcGIS.Desktop.Layout.GraphicElement](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11072.html) and are identical in their implementation to graphics elements added to a layout for similar purposes.

Each element in a graphics layer will have its own unique name across all graphics layers in the map. A graphic element's name acts as the primary key for all the elements within a map (or layout). Their visibility is controlled by the graphics layer. If the coordinate system of the map container changes, graphics elements will remain in their assigned geographic position. However, because graphic elements are not features, they do not have associated attributes and cannot be queried.

As of **2.6** graphics layers are supported in 2D only. Multipatch geometry is not supported at **2.6**. When dealing with multipatches, developers should use the existing [mapview add overlay methods](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9965.html) instead.

## Creating Graphics Layer

To create a graphics layer use the `LayerFactory.Instance.CreateLayer<T>()` templated "flavor" and set the templated type to be `GraphicsLayer`. For the layer creation params use [GraphicsLayerCreationParams](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic29555.html). Graphics layers, same as other layers, can be added directly to the TOC or as a child of a group layer. By default, Graphics layers are added to the top of the TOC unless otherwise specified. Their drawing order is controlled by their position in the TOC also the same as other layer (this is different than the behavior of graphics in the map overlay which always renders on top of all other map content). In the following example we are adding a graphics layer called "Graphics Layer" to the currently active map. We are checking the map type to ensure it is 2D.

```cs

 var map = MapView.Active.Map;
 if (map.MapType != MapType.Map)
    return;// not 2D

 var gl_param= new GraphicsLayerCreationParams { Name = "Graphics Layer" };
 QueuedTask.Run( () => {
   //By default will be added to the top of the TOC
   var grahicsLayer = LayerFactory.Instance.CreateLayer<GraphicsLayer>(gl_param, map);

   //or add to the bottom of the TOC
   //LayerFactory.Instance.CreateLayer<GraphicsLayer>(gl_param, map, LayerPosition.AddToBottom);

   //or add a graphics layer to a group layer...
   //var group_layer = map.GetLayersAsFlattenedList().OfType<GroupLayer>().First();
   //LayerFactory.Instance.CreateLayer<GraphicsLayer>(gl_param, group_layer);

   //TODO...use the graphics layer

 });
```

## Accessing Graphics Layer

Graphics layers are retrieved from the Map's layers collection in the same way as other layers. Use `map.GetLayersAsFlattenedList()` and cast the returned layers to be `.OfType<GraphicsLayer>()` or search for a specific Graphics Layer by uri or name using `map.FindLayer(...)` and `map.FindLayers(...)` respectively.

```cs
 //get the first graphics layer in the map's collection of graphics layers
 var grahicsLayer = map.GetLayersAsFlattenedList().OfType<GraphicsLayer>().FirstOrDefault();
 if (grahicsLayer != null) {
    ...
```


### TargetGraphicsLayer

The "TargetGraphicsLayer" is a special property on the map. It points to the graphics layer that will act as the target for the interactive drawing tools (used to create new map graphics). It the TargetGraphicsLayer has not been set when the Graphics tab is activated on the UI, it will default to the selected graphics layer in the TOC. If no graphics layer is selected in the TOC, it will default to the first Graphics Layer (in the TOC). The TargetGraphicsLayer itself, is shown on the Graphics tab in the "Target layer:" combo. To set it programatically, retrieve the desired graphics layer instance from the map and set it as the TargetGraphicsLayer: `map.TargetGraphicsLayer = graphicsLayer;`.







