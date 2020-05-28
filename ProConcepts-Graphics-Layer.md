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

 * [Background](#background)
 * [Creating Graphics Layer](#creating-graphics-layer)
 * [Accessing Graphics Layer](#accessing-graphics-layer)
    * [TargetGraphicsLayer](#targetgraphicslayer)
    * [CIM Definition](#cimdefinition)
 * [Add Elements](#add-elements)
    * [CIMGraphic](#cimgraphic)
 * [Select and UnSelect Elements](#select-and-unselect-elements)
 * [ElementSelectionChangedEvent](#elmentselectionchangedevent)
 * [Group and Ungroup Elements](#group-and-ungroup-elements)
 * [Remove Elements](#remove-elements)
 * [Z-Order](#z-order)

## Background

[Graphics layers](https://pro.arcgis.com/en/pro-app/help/mapping/layer-properties/graphics-layers.htm) are a special kind of layer designed to work with [graphic elements](https://pro.arcgis.com/en/pro-app/help/mapping/layer-properties/work-with-graphic-elements-in-a-map.htm). Graphics elements can contain a geometry or a picture and provide a way to include a simple annotation or highlight on a given map. Graphics elements can be used to visualize a map _without_ the need to create features. Graphics elements derive from [ArcGIS.Desktop.Layout.GraphicElement](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11072.html) and are identical in their implementation to graphics elements added to a layout for similar purposes.

Each element in a graphics layer will have its own unique name across all graphics layers in the map. A graphic element's name acts as the primary key for all the elements within a map (or layout). Their visibility is controlled by the graphics layer. If the coordinate system of the map container changes, graphics elements will remain in their assigned geographic position. However, because graphic elements are not features, they do not have associated attributes and cannot be queried.

As of **2.6** graphics layers are supported in 2D only. Multipatch geometry is not supported at **2.6**. When dealing with multipatches, developers should use the existing [mapview add overlay methods](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9965.html) instead.

## Creating Graphics Layer

To create a [GraphicsLayer](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29542.html) use the `LayerFactory.Instance.CreateLayer<T>()` templated "flavor", [topic26527.html](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic26527.html), and set the templated type to be `GraphicsLayer`. For the layer creation params use [GraphicsLayerCreationParams](https://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic29555.html). Graphics layers, same as other layers, can be added directly to the TOC or as a child of a group layer. By default, Graphics layers are added to the top of the TOC unless otherwise specified. Their drawing order is controlled by their position in the TOC also the same as other layer (this is different than the behavior of graphics in the map overlay which always renders on top of all other map content). In the following example we are adding a graphics layer called "Graphics Layer" to the currently active map. We are checking the map type to ensure it is 2D.

```cs

 var map = MapView.Active.Map;
 if (map.MapType != MapType.Map)
    return;// not 2D

 var gl_param= new GraphicsLayerCreationParams { Name = "Graphics Layer" };
 QueuedTask.Run( () => {
   //By default will be added to the top of the TOC
   var grahicsLayer = LayerFactory.Instance.CreateLayer<GraphicsLayer>(gl_param, map);

   //or add to the bottom of the TOC
   //LayerFactory.Instance.CreateLayer<GraphicsLayer>(gl_param, map, 
   //                                                   LayerPosition.AddToBottom);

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

The ["TargetGraphicsLayer"](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29586.html) is a special property on the map. It points to the graphics layer that will act as the target for the interactive drawing tools (used to create new map graphics). It the TargetGraphicsLayer has not been set when the Graphics tab is activated on the UI, it will default to the selected graphics layer in the TOC. If no graphics layer is selected in the TOC, it will default to the first Graphics Layer (in the TOC). To set it programatically, retrieve the desired graphics layer instance from the map and set it as the TargetGraphicsLayer: `map.TargetGraphicsLayer = graphicsLayer;`. Users can interactively change the TargetGraphicsLayer via the "Target layer:" combo on Graphics tab.

## CIM Definition

Like all layers, Graphics Layers contain a CIM Definition, in this case `CIMGraphicsLayer`. The CIM Definition, however, does not contain the graphics elements. For optimization reasons, the graphics themselves are stored in what is called "Element Storage", an external binary file managed by native (cpp) code associated with the layer. The "normal" layer properties, such as visibility, selectablity, minimum and maximum viewing scales, names and so forth are accessible via the CIM (in addition to the managed properties and "set" methods on the model).

## Add Elements

Graphics layer provides a number of [AddElement](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29410.html) overloads for adding elements as CIMGraphics. Point, multi-point, line, envelope, polygon, text, and picture graphics can currently be added to a graphics layer. Multipatch geometry is currently not supported.

To add an element either provide the "raw" geometry and a (optional) symbol or create the [CIMGraphic](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic1903.html) first within add-in code. Internally, when a geometry is provided, the graphics layer itself creates a CIMGraphic using the symbol that was provided or a default if the provided symbol was null. When a graphics element is created it is given a unique name - unique across all element content in all layers for the given map - and its top-level parent is set as the graphics layer to which it was added. The returned [GraphicElement](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic11072.html) will contain the original CIMGraphic that was used to create it.

```cs

  var graphicsLayer = MapView.Active.Map.GetLayersAsFlattenedList()
	.OfType<ArcGIS.Desktop.Mapping.GraphicsLayer>().FirstOrDefault();
			if (graphicsLayer == null)
				return;
  //place a point graphic in the middle of the map
  QueuedTask.Run(() =>  {
    var extent = MapView.Active.Extent;
    var location = extent.Center;
    //use the default symbology (a black circle)
    var ge = graphicsLayer.AddElement(location);
    var cimGraphic = ge.GetGraphic() as CIMPointGraphic;//get the contained CIMGraphic

    //specify a symbol
    var pt_symbol = SymbolFactory.Instance.ConstructPointSymbol(
                          ColorFactory.Instance.GreenRGB);
    graphicsLayer.AddElement(location, pt_symbol);

    //create a CIMGraphic 
    var graphic = new CIMPointGraphic() {
        Symbol = pt_symbol.MakeSymbolReference(),
	Location = location
    };
    graphicsLayer.AddElement(graphic);
    ...

```

Note: there are two limits for adding elements to a graphics layer (or layout):
 * A maximum graphics count of 4000 elements (to include group elements) per map
 * A total combined size limit of 10MB per map (meaning the combined size of all elements cannot exceed the size limit)

Whichever limit is hit first (if a limit is hit) will result in a `InValidOperationException`. Elements will have to be removed at that point before more can be added.

### CIMGraphic

Each `GraphicElement` contains the original `CIMGraphic` used to create it. To access and update the contained CIMCGraphic use the `GraphicElement.GetGraphic(), SetGraphic(cimGraphic)` method pair. For example, use the contained graphic to retrieve all text elements within a graphics layer:

```cs
  
  var all_text = graphicsLayer.GetElementsAsFlattenedList()
                    .Where(e => e.GetGraphic() is CIMTextGraphic);
```

Changes can be made to symbology and/or geometry of the graphic element and applied back via SetGraphic.

```cs
 //within a queued Task
 //get the first line element in the layer
 var ge = graphicsLayer.FindElement("Line 10") as GraphicElement;
 var graphic = ge.GetGraphic();
 if (graphic is CIMLineGraphic lineGraphic) {
    //change its symbol
    lineGraphic.Symbol = 
     SymbolFactory.Instance.ConstructLineSymbol(
       SymbolFactory.Instance.ConstructStroke(
	 ColorFactory.Instance.BlueRGB, 2, SimpleLineStyle.DashDot)).MakeSymbolReference();
     //apply the change
     ge.SetGraphic(lineGraphic);
  }
```

Note: The `GraphicElement.Graphic` property is deprecated at 2.6. Use GetGraphic instead.

## Select and UnSelect Elements

When a graphics element or group element is selected, it means its bounding box is displayed on the view and grab handles are also shown. Selected elements can be moved and resized interactively with any of the COTS graphics tools.

Setting elements as selected can be done programmatically or graphically on the view. Programmatic selection takes the element or elements to be selected and highlights them on the screen. Graphic selection uses the selection geometry to intersect the geometries of those elements (graphic or group) that will be selected and then highlights them. In this example, all the elements with a name beginning with "Text" are selected programmatically:

```cs

 //on the QueuedTask
 var elements = graphicsLayer.GetElementsAsFlattenedList()
                     .Where(e => e.Name.StartsWith("Text"));
 graphicsLayer.SelectElements(elements);

```

In this example a sketch geometry is being used to do a graphic element selection on the view:

```cs
 //on the QueuedTask...note: the selected elements may belong to more than one
 //layer...
 var elems = MapView.Active.SelectElements(selPoly, SelectionCombinationMethod.New);

```

When selecting elements programmatically, only a group element or its children can be selected but not both. This is reflected on the display when selected elements are highlighted. Note that the child elements nested within a given group element are never highlighted in conjunction with their parent - it's an either/or. If you specify a group element and one or more of its children in the list of elements to be selected then the child elements are filtered out of the list. When  selecting graphically, the view element selection automatically applies the same filtering logic (the same is true for element selection on a layout) so that if a group element and one or more of its children are intersected by the selection geometry, the parent group element will be element that is selected.

<table>
<tr><th>Group can be selected...or</th><th>Its children can be selected....but not both</th></tr>
<tr>
  <td><img src="https://github.com/Esri/arcgis-pro-sdk/blob/gh-pages/images/ProConcepts_MapAuthoring/Graphics_group1.png" alt="Group element selected"/></td>
  <td><img src="https://github.com/Esri/arcgis-pro-sdk/blob/gh-pages/images/ProConcepts_MapAuthoring/Graphics_children1.png" alt="Child elements selected"/></td></tr>
</table>

In this example, a group element and its children are being specified for selection. The selection logic will filter out the children selecting only the (top most) parent - the group element in this case.

```cs
 //on the QueuedTask
 //get a group element
 var group = graphicsLayer.GetElements().OfType<GroupElement>().First();
 //try to select the group element and its children
 var elements = new List<Element>() { group };
 elements.AddRange(group.Elements);
 //children are filtered out...
 graphicsLayer.SelectElements(elements);//only the group element will be selected...
				
```

Unselecting elements is the same as programmatic selection only in reverse. The list of elements provided as the argument to UnSelectElements (or UnSelectElement if a single element is unselected) are unselected. Their highlight on the view is cleared. Specifying an empty or null list of elements as the parameter results in all elements for the graphics layer being unselected. Specify a null element as the element to be unselected via UnSelectElement (singular) will throw a `ArgumentNullException`.

```cs
  //On the QueuedTask...
  //unselect the first element in the currently selected elements
  var elem = graphicsLayer.GetSelectedElements().FirstOrDefault();
  if (elem != null)
     graphicsLayer.UnSelectElement(elem);//will throw if 'elem' is null

  //unselect all elements
  graphicsLayer.UnSelectElements();//equivalent to graphicsLayer.ClearSelection()
```

### ElementSelectionChangedEvent

Whenever the selection on a graphics layer changes (elements are selected or unselected), the [ArcGIS.Desktop.Mapping.Events.ElementSelectionChangedEvent](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29701.html) is fired. The [event args](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29710.html) contain the container whose selection changed and the count of elements selected. If the selection change was an unselect or clear select, the count of selected elements will be zero. The event can fire more than once per selection. For example, assume a map contains two graphics layers with some elements already selected on one of the layers. Another selection is made (eg with the COTS select elements tool) in the layer with no elements selected. The ElementSelectionChangedEvent fires twice. Once for the graphics layer whose selection changed because elements were selected (via the tool) and once for the graphics layer whose selection got _cleared_ because no elements were selected (by the tool). Subscribing to the event is shown below:

```cs
 //subscribe to the ElementSelectionChangedEvent event
 ArcGIS.Desktop.Mapping.Events.ElementSelectionChangedEvent.Subscribe((args) => {
    //check the container is a graphics layer - could be a Layout (or even map view)
    if (args.ElementContainer is ArcGIS.Desktop.Mapping.GraphicsLayer graphicsLayer) {
         //get the total selection count for the container
	 var count = args.SelectedElementCount;
         //Check count - could have been an unselect or clearselect
	 if (count > 0) {
            //this is a selection or add to selection
	    var elems = graphicsLayer.GetSelectedElements();
	     //TODO process the selection...
	 }
         else {
            //This is an unselect or clear select
           //TODO process the unselect or clear select
	}
     }
   });
```

## Group and Ungroup Elements

To add or remove elements to a group use the [GroupElements](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29435.html) and [UnGroupElement](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29446.html) or [UnGroupElements](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29447.html) methods respectively.

When elements are grouped (to include other group elements) a new group element is created that contains the "grouped" elements. The elements' [parent](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic11084.html) is set to the newly created Group Element. Elements can be grouped in any number of nested hierarchies (groups contained within groups contained within groups ....) as required. Ungrouping elements ungroups the elements within the specified group element hierarchy. Elements should be ungrouped from the _top down_ **not** the bottom up. To ungroup multiple hierarchies, UnGroupElement(s) should be called multiple times starting with the top most group element in the hierarchy. 

The bounding box of a group element will be set to the union of the bounding boxes of all its contained elements. Child elements are accessed via the group element [Elements](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic11084.html) property.

Accessing elements contained within a nested hierarchy requires recursing the `Elements` collection of each Group Element in a given element's parent hierarchy. Note: the top most parent of _all_ elements is always its container - either a layout of GraphicsLayer.

```cs

 //on the QueuedTask
 //group some elements
 var group_elem = graphicsLayer.GroupElements(graphicsLayer.GetSelectedElements());

 //flattening the element collection of a GroupElement
 var flat_list = new List<Element>();
 Flatten(group_elem.Elements, flat_list);
 ...
 
 //check the parent
 var parent = group_elem.Elements.First().GetParent();//will be the group element
 //top-most parent
 var top_most = group_elem.Elements.First().GetParent(true);//will be the GraphicsLayer

 //flatten the list of elements
 private static void Flatten(IEnumerable<Element> elements, IList<Element> flattened) {
      foreach (var element in elements)
      {
        flattened.Add(element);

        // Tail recursion for Group Elements.
        if (element is GroupElement)
          Flatten((element as GroupElement).Elements, flattened);
      }
    }
```

## Remove Elements

Use [RemoveElement](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29436.html) or [RemoveElements](https://prodev.arcgis.com/en/pro-app/sdk/api-reference/#topic29437.html) specifying the element or elements to be removed. Removing a Group Element will remove all of its children. Specifying null or an empty list as the list of elements to be removed results in a no-op.

```cs
 //on the QueuedTask
 //remove all the currently selected elements
 graphicsLayer.RemoveElements(graphicsLayer.GetSelectedElements());

```

## Z-Order

Z-Order, similar to WPF, powerpoint, and other applications 
