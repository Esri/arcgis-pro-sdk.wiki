The mapping functionality in ArcGIS Pro is delivered through the ArcGIS.Desktop.Mapping assembly. Map Exploration provides classes and members that support navigating and interacting with views of a map. This includes modifying the view's extent by zooming to layers, features, and bookmarks, and interactively selecting or returning features that intersect a given sketch geometry.

* ArcGIS.Desktop.Mapping.dll
* ArcGIS.Desktop.Extensions.dll

```
Language:      C# and Visual Basic
Subject:       Map Exploration
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          02/22/2016
ArcGIS Pro:    1.2
Visual Studio: 2013, 2015
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [MapView](#mapview)
    * [Navigation](#navigation)
    * [Select and Identify](#select-and-identify)
 * [Camera](#camera)
    * [Viewing Modes](#viewing-modes)
    * [2D Camera](#2d-camera)
    * [3D Camera](#3d-camera)
    * [Viewpoint](#viewpoint)
 * [MapTool](#maptool)
    * [Mouse and Keyboard events](#mouse-and-keyboard-events)
    * [Creating a Sketch](#creating-a-sketch)
 * [Animation](#animation)

## MapView
A project can contain multiple maps, either 2D or 3D, and each defines the collection of layers that make up that map. A map view is simply a view of a map. Map views are the primary interface used to display, navigate, select, identify, and edit data in a 2D or 3D map. The [MapView](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11689.html) class provides properties and methods to navigate and interact with layers in the map. The map being visualized in the view can be accessed via the Map property.  
 
There can be multiple map views open at a given time, but there can only be one active map view. The active map view will set the context for the ribbon and many of the dock panes in the application. For example, the map Contents pane will reflect the layers of the active map view's map. The instance of the active map view can be accessed via the static [Active](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11776.html) property on [MapView](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11689.html). The active property will return null if there is no active map view. This is useful when writing commands designed to interact with the active map.

![Active Map View](http://ArcGIS.github.io/arcgis-pro-sdk/images/ProConcepts_MapExploration/ActiveMapView.png)

The map view also provides the context for the selected items in the Contents pane. For example, the [GetSelectedLayers](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11703.html) method returns the collection of layers that are currently selected in the Contents pane. This context is used to determine which contextual tabs to show, for example, when one or more feature layers are selected, the Feature Layer tab group will display, and the commands will act on the selected feature layers. This is useful when writing commands to work with the selected items in the Contents pane.

### Navigation
The map view's camera defines the area being displayed in the map. The camera can be accessed via the [Camera](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11778.html) property on the map view. You can set the map view's camera by using the [ZoomTo(Camera)](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11755.html) method. In addition to directly setting the camera, there are several overload methods for [ZoomTo](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11754.html) and [PanTo](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11714.html) that can be used to zoom to the extent of a layer, the definition of a bookmark, a specific geometry, and so on. 

### Select and identify
In some cases, you may want to provide a tool that allows the user to interactively click and sketch in the map and select or get a collection of features that intersect the sketch. The [MapTool](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9768.html) abstract class provides an easy way to author a tool that can create a sketch in the map view and return the geometry from the sketch. This geometry can then be passed into the [SelectFeatures](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11738.html) or [GetFeatures](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11702.html) method to select or return the collection of features that intersect the geometry.  

## Camera
The camera serves as a tool to display the world or map, and it can be moved through space to change your view. The camera describes your active point of view, in both 2D and 3D, on the map. You can get the current camera from the view using the [Camera](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11778.html) property. You can set the camera by calling the [ZoomTo(Camera)](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11755.html) method and passing in the desired camera.

The virtual camera is your window to the map. Much like a physical camera you can manipulate in the real world, the ArcGIS Pro virtual camera is moved around to view the map (in both 2D and 3D). The movement of the camera is done in coordinates of the map or the 3D axis system (X, Y, and Z).

![Camera in a 3D Scene](http://ArcGIS.github.io/arcgis-pro-sdk/images/ProConcepts_MapExploration/Camera1.png)

### Viewing modes
Both 2D and 3D properties are available on the camera object. If the map view's [ViewingMode](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11783.html) is Map, you can set 2D properties. If the [ViewingMode](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11783.html) is SceneGlobal or SceneLocal, you can set 3D properties.

### 2D camera
In 2D, the camera defines its viewing location using X and Y. The values are in the same units as those defined by the camera’s spatial reference. This will be the center point of the 2D view’s extent. The viewing direction, or rotation, of the map is defined using the camera’s [Heading](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11214.html) property. The camera’s [Scale](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11217.html) property then defines how far the view is zoomed in or out. The value is expressed as a double representing the value on the right side of the ratio. For example, a value of 1000 is equal to a scale of 1:1000.

### 3D camera
In 3D, the camera defines its viewing location using X, Y, and Z. As with 2D, the values are stored in the same units as those defined by the camera’s spatial reference, with the additional possibility that XY units and Z units may be different. The viewing direction is defined by a combination of the [Heading](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11214.html), [Pitch](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11215.html), and [Roll](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11216.html) properties, which rotate, tilt, and roll how the camera looks at the content in the map.

![Camera movement in a 3D Scene](http://ArcGIS.github.io/arcgis-pro-sdk/images/ProConcepts_MapExploration/Camera2.png)

### Viewpoint
You can use a camera to define either the coordinate you're looking from (the observer) or the position that you are looking at (the target) using the [Viewpoint](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11219.html) property. If you set the Viewpoint to LookFrom, the camera viewing location will be the coordinate of the observer. If you set the Viewpoint to LookAt, the camera viewing location will be the coordinate of the target. The camera returned from the map view's Camera property will always have a Viewpoint of LookAt.

## MapTool
[MapTool](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9768.html) is an abstract base class that represents a tool command used to perform interactive operations on a [MapView](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11689.html). It provides virtual methods that can be overridden to perform actions when keyboard and mouse events occur in the map view. It also provides properties that can be set to configure the behavior of the tool, as well as methods that wrap common functions when interacting with the view. This base class will be used to create tools to interactively identify and select features in the view as well as when creating custom construction and editing tools.

### Mouse and keyboard events
[MapTool](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9768.html) provides several virtual methods such as [OnToolMouseDown](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9799.html) and [OnToolKeyDown](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9797.html) that are called when the corresponding event occurs in the map view. By overriding these methods in the derived class, you can perform actions when these events occur. The mouse events provide event arguments that contain information such as which mouse button was used, as well as the ClientPoint, relative to the top left corner of the map view, where the event occurred. The client point can be passed into the [ClientToMap](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11696.html) method to return the corresponding location in the map. The keyboard events provide event argument that provides information such as which key was used.

These virtual methods are intended to perform synchronous operations. If you need to execute any asynchronous code, you should set the handled property on the event arguments to true. By doing this, the corresponding Handle...Async virtual method will be called with the same event arguments. For example, to perform an asynchronous operation when the left mouse button is pressed, you would do the following:

```C#

protected override void OnToolMouseDown(MapViewMouseButtonEventArgs  e)
{
  if (e.ChangedButton == System.Windows.Input.MouseButton.Left)
    e.Handled = true; //Handle the event to get the call to the async method
}

protected override Task HandleMouseDownAsync(MapViewMouseButtonEventArgs e)
{
  return QueuedTask.Run(() =>
  {
    var mapPoint = MapView.Active.ClientToMap(e.ClientPoint);
    ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(string.Format("X: {0} Y: {1} Z: {2}",
                   mapPoint.X, mapPoint.Y, mapPoint.Z), "Map Coordinates");
  });
}

```



### Creating a sketch
By setting the [IsSketchTool](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9813.html) property to true, the tool will create a sketch in the map view with a left mouse click. The geometry type of the sketch can be set using the [SketchType](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9819.html) property, and the [SketchOutputMode](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9817.html) property can be used to specify whether the sketch geometry will be created in screen or map coordinates. If you want the tool to snap while sketching set the [UseSnapping](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9821.html) property to true. When the sketch is finished, the virtual method [OnSketchCompleteAsync](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic9792.html) will be called, and it will pass in the geometry that was created by the sketch. By overriding this method in the derived class, you can take the geometry and perform a selection, identify, create or modify features, and so on. When performing an interactive selection or identify using the [SelectFeatures](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11738.html) or [GetFeatures](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11702.html) method, it's important to note that only geometries in screen coordinates are supported in 3D. In 2D, both map and screen geometries are supported.

## Animation
Animation is the process of creating a collection of sequential images and playing them back quickly to create an illusion of movement. Each image, just like a picture you take with a camera, marks a significant instance in time, and is called a keyframe. In ArcGIS Pro, animations are authored by defining a set of keyframes that the system uses to create interpolated intermediate frames. Animations can interpolate the camera position, map time, map range, and layer visibility and transparency.

[Animation](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11122.html) is a property of the Map and stores a collection of tracks which are containers for the keyframes. The tracks are returned from the [Tracks](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11132.html) property and this property always returns 4 tracks: a [CameraTrack](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11237.html), a [TimeTrack](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic12182.html), a [RangeTrack](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11877.html) and a [LayerTrack](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11570.html). Each track stores a corresponding keyframe type: [CameraKeyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11223.html), [TimeKeyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic12152.html), [RangeKeyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11868.html), and [LayerKeyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11561.html). The track is used to get the collection of keyframes in addition to creating and deleting keyframes. 

```C#

public List<CameraKeyframe> GetCameraKeyframes()
{
  var mapView = MapView.Active;
  if (mapView != null)
    return null;

  var animation = mapView.Map.Animation;
  var cameraTrack = animation.Tracks.OfType<CameraTrack>().First(); //There will always be only 1 CameraTrack in the animation.
  return cameraTrack.Keyframes.OfType<CameraKeyframe>().ToList();
}

```

A [Keyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11459.html) is a visual way-point along the animation path in a map or scene. When an animation is played, values such as the location of the camera, the current map time, the current map range, and layer transparencies are interpolated between the stored states defined by the keyframe using a configurable transition type. The keyframe stores one or more values, a transition for each value and the time it exists in the track. The transition type defines how the value is interpolated from the corresponding value in the previous keyframe to its value.

For example, let's say we have 2 keyframes in a track one at a time of 0 seconds and the second at a time of 3 seconds. The first keyframe has a value for X of 1 and the second keyframe has a value for X of 5. The second keyframe defines the transition for X as [Linear](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic59.html). What this means is at 0 seconds in the animation X is 1, at 3 seconds X is 5 and at 1.5 seconds or halfway between the value of X would be 3.

If we apply this example to the [Camera](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11201.html) which has several values including X, Y, Z which define the viewing location and Pitch, Heading and Roll which define the viewing rotation the [CameraKeyframe](http://pro.arcgis.com/en/pro-app/sdk/api-reference/#topic11223.html) will store all of these values in addition to a transition for each value.  These values and transitions define the path the camera moves during the animation.