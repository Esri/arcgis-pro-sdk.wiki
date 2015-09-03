
```
Language:      C#
Subject:       MapExploration
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          7/13/2015
ArcGIS Pro:    ArcGIS Pro 1.1
Visual Studio: Visual Studio 2013
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

##Get the active map's name
```cs
public string GetActiveMapName()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return null;

  //Return the name of the map currently displayed in the active map view.
  return mapView.Map.Name;
}
```
  
##Select all feature layers in TOC
```cs
public void SelectAllFeatureLayersInTOC()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return;

  //Zoom to the selected layers in the TOC
  var featureLayers = mapView.Map.Layers.OfType<FeatureLayer>();
  mapView.SelectLayers(featureLayers.ToList());
}
```
  
##Flash selected features
```cs
public Task FlashSelectedFeaturesAsync()
{
  return QueuedTask.Run(() =>
  {
    //Get the active map view.
    var mapView = MapView.Active;
    if (mapView == null)
      return;

    //Get the selected features from the map and filter out the standalone table selection.
    var selectedFeatures = mapView.Map.GetSelection()
      .Where(kvp => kvp.Key is BasicFeatureLayer)
      .ToDictionary(kvp => (BasicFeatureLayer)kvp.Key, kvp => kvp.Value);

    //Flash the collection of features.
    mapView.FlashFeature(selectedFeatures);
  });
}
```
  
##Test if the view is 3D
```cs
public bool IsView3D()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return false;

  //Return whether the viewing mode is SceneLocal or SceneGlobal
  return mapView.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneLocal || mapView.ViewingMode == ArcGIS.Core.CIM.MapViewingMode.SceneGlobal;
}
```
  
##Rotate the map view
```cs
public void RotateView(double heading)
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return;

  //Get the camera for the view, adjust the heading and zoom to the new camera position.
  var camera = mapView.Camera;
  camera.Heading = heading;
  mapView.ZoomToAsync(camera, TimeSpan.Zero);
}
```
  
##Zoom to an extent
```cs
public async Task<bool> ZoomToExtentAsync(double xMin, double yMin, double xMax, double yMax, ArcGIS.Core.Geometry.SpatialReference spatialReference)
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return false;

  //Create the envelope
  var envelope = await QueuedTask.Run(() => ArcGIS.Core.Geometry.EnvelopeBuilder.CreateEnvelope(xMin, yMin, xMax, yMax, spatialReference));

  //Zoom the view to a given extent.
  return await mapView.ZoomToAsync(envelope, TimeSpan.FromSeconds(2));
}
```
  
##Zoom to visible layers
```cs
public Task<bool> ZoomToVisibleLayersAsync()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return Task.FromResult(false);

  //Zoom to all visible layers in the map.
  var visibleLayers = mapView.Map.Layers.Where(l => l.IsVisible);
  return mapView.ZoomToAsync(visibleLayers);
}
```
  
##Zoom to selected layers in TOC
```cs
public Task<bool> ZoomToTOCSelectedLayersAsync()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return Task.FromResult(false);

  //Zoom to the selected layers in the TOC
  var selectedLayers = mapView.GetSelectedLayers();
  return mapView.ZoomToAsync(selectedLayers);
}
```
  
##Zoom to previous camera
```cs
public Task<bool> ZoomToPreviousCameraAsync()
{
  //Get the active map view.
  var mapView = MapView.Active;
  if (mapView == null)
    return Task.FromResult(false);

  //Zoom to the selected layers in the TOC
  if (mapView.HasPreviousCamera())
    return mapView.PreviousCameraAsync();

  return Task.FromResult(false);
}
```
  
##Zoom to a bookmark with a given name
```cs
public Task<bool> ZoomToBookmarkAsync(string bookmarkName)
{
  return QueuedTask.Run(() =>
  {
    //Get the active map view.
    var mapView = MapView.Active;
    if (mapView == null)
      return false;

    //Get the first bookmark with the given name.
    var bookmark = mapView.Map.GetBookmarks().FirstOrDefault(b => b.Name == bookmarkName);
    if (bookmark == null)
      return false;

    //Zoom the view to the bookmark.
    return mapView.ZoomTo(bookmark);
  });
}
```
  
##Create a new bookmark using the active map view
```cs
public Task<Bookmark> AddBookmarkAsync(string name)
{
  return QueuedTask.Run(() =>
  {
    //Get the active map view.
    var mapView = MapView.Active;
    if (mapView == null)
      return null;

    //Adding a new bookmark using the active view.
    return mapView.Map.AddBookmark(mapView, name);
  });
}
```
  
##Remove bookmark with a given name
```cs
public Task RemoveBookmarkAsync(Map map, string name)
{
  return QueuedTask.Run(() =>
  {
    //Find the first bookmark with the name
    var bookmark = map.GetBookmarks().FirstOrDefault(b => b.Name == name);
    if (bookmark == null)
      return;

    //Remove the bookmark
    map.RemoveBookmark(bookmark);
  });
}
```
  
##Get the collection of bookmarks for the project
```cs
public Task<ReadOnlyObservableCollection<Bookmark>> GetProjectBookmarksAsync()
{
  //Get the collection of bookmarks for the project.
  return QueuedTask.Run(() => Project.Current.GetBookmarks());
}
```
  
##Change the thumbnail for a bookmark
```cs
public Task SetThumbnailAsync(Bookmark bookmark, string imagePath)
{
  //Set the thumbnail to an image on disk, ie. C:\Pictures\MyPicture.png.
  BitmapImage image = new BitmapImage(new Uri(imagePath, UriKind.RelativeOrAbsolute));
  return QueuedTask.Run(() => bookmark.SetThumbnail(image));
}
```
  
##Project camera into a new spatial reference
```cs
public Task<Camera> ProjectCamera(Camera camera, ArcGIS.Core.Geometry.SpatialReference spatialReference)
{
  return QueuedTask.Run(() =>
  {
    var mapPoint = MapPointBuilder.CreateMapPoint(camera.X, camera.Y, camera.Z, camera.SpatialReference);
    var newPoint = GeometryEngine.Project(mapPoint, spatialReference) as MapPoint;
    var newCamera = new Camera()
    {
      X = newPoint.X,
      Y = newPoint.Y,
      Z = newPoint.Z,
      Scale = camera.Scale,
      Pitch = camera.Pitch,
      Heading = camera.Heading,
      Roll = camera.Roll,
      Viewpoint = camera.Viewpoint,
      SpatialReference = spatialReference
    };
    return newCamera;
  });
}
```
  
##Step forward in time by 1 month
```cs
public void StepMapTime()
{
  //Get the active view
  MapView mapView = MapView.Active;
  if (mapView == null)
    return;

  //Step current map time forward by 1 month
  TimeDelta timeDelta = new TimeDelta(1, TimeUnit.Months);
  mapView.Time = mapView.Time.Offset(timeDelta);
}
```
  
##Change symbol for a sketch tool
```cs
internal class SketchTool_WithSymbol : MapTool
{
  public SketchTool_WithSymbol()
  {
    IsSketchTool = true;
    SketchOutputMode = SketchOutputMode.Map; //Changing the Sketch Symbol is only supported with map sketches.
    SketchType = SketchGeometryType.Rectangle;
  }

  protected override Task OnToolActivateAsync(bool hasMapViewChanged)
  {
    return QueuedTask.Run(() =>
    {
      //Set the Sketch Symbol if it hasn't already been set.
      if (SketchSymbol != null)
        return;
      var polygonSymbol = SymbolFactory.ConstructPolygonSymbol(ColorFactory.CreateRGBColor(24, 69, 59), SimpleFillStyle.Solid, SymbolFactory.ConstructStroke(ColorFactory.Black, 1.0, SimpleLineStyle.Dash));
      SketchSymbol = SymbolFactory.MakeSymbolReference(polygonSymbol);
    });
  }
}
```
  
##Create a tool to the return coordinates of the point clicked in the map
```cs
internal class GetMapCoordinates : MapTool
{
  protected override void OnToolMouseDown(MapViewMouseButtonEventArgs e)
  {
    if (e.ChangedButton == System.Windows.Input.MouseButton.Left)
      e.Handled = true; //Handle the event args to get the call to the corresponding async method
  }

  protected override Task HandleMouseDownAsync(MapViewMouseButtonEventArgs e)
  {
    return QueuedTask.Run(() =>
    {
      //Convert the clicked point in client coordinates to the corresponding map coordinates.
      var mapPoint = MapView.Active.ClientToMap(e.ClientPoint);
      ArcGIS.Desktop.Framework.Dialogs.MessageBox.Show(string.Format("X: {0} Y: {1} Z: {2}",
                     mapPoint.X, mapPoint.Y, mapPoint.Z), "Map Coordinates");
    });
  }
}
```
  
##Create a tool to identify the features that intersect the sketch geometry
```cs
internal class CustomIdentify : MapTool
{
  public CustomIdentify()
  {
    IsSketchTool = true;
    SketchType = SketchGeometryType.Rectangle;

    //To perform a interactive selection or identify in 3D or 2D, sketch must be created in screen coordinates.
    SketchOutputMode = SketchOutputMode.Screen;
  }

  protected override Task<bool> OnSketchCompleteAsync(Geometry geometry)
  {
    return QueuedTask.Run(() =>
    {
      var mapView = MapView.Active;
      if (mapView == null)
        return true;

      //Get all the features that intersect the sketch geometry and flash them in the view. 
      var results = mapView.GetFeatures(geometry);
      mapView.FlashFeature(results);

      //Show a message box reporting each layer the number of the features.
      MessageBox.Show(String.Join("\n", results.Select(kvp => String.Format("{0}: {1}", kvp.Key.Name, kvp.Value.Count()))), "Identify Result");
      return true;
    });
  }
}
```
  


<!-- Manually modify page only after this tag -->


##Flash a single Feature on the active map pane
```cs
// Flash the Feature
var SelectedFeatureLayer = ... // the BasicFeatureLayer for which to flash the feature
var Oid = ... // object id
IReadOnlyDictionary<BasicFeatureLayer, List<long>> flashFeature = 
    new Dictionary<BasicFeatureLayer, List<long>>()
       {{SelectedFeatureLayer, new List<long>(){Oid}}};
FlashFeaturesAsync(flashFeature);
```

##Zoom to the extent of all selected features regardless of Feature Layer
```cs
/// <summary>
/// Zoom to selection
/// </summary>
private async void Zoom2Select()
{
    var mapView = MapView.Active;
    if (mapView == null) return;
    await QueuedTask.Run(() =>
    {
        //select features that intersect the sketch geometry
        var selection =  mapView.Map.GetSelection()
                .Where(kvp => kvp.Key is BasicFeatureLayer)
                .ToDictionary(kvp => (BasicFeatureLayer)kvp.Key, kvp => kvp.Value);

        //zoom to selection
        MapView.Active.ZoomToAsync(selection.Select(kvp => kvp.Key), true);
    });
}
```  

##Convert selected features for a FeatureLayer into DataTable

```cs
private async void GetSelectedFeatures(FeatureLayer selectedFeatureLayer)
{
    //Get the active map view.
    var mapView = MapView.Active;
    if (mapView == null || selectedFeatureLayer == null) return;
    await QueuedTask.Run(() =>
    {
        // Get all selected features for selectedFeatureLayer
        // and populate a datatable with data and column headers
        var resultTable = new DataTable();
        using (var rowCursor = selectedFeatureLayer.GetSelection().Search(null))
        {
            bool bDefineColumns = true;
            while (rowCursor.MoveNext())
            {
                var anyRow = rowCursor.Current;
                if (bDefineColumns)
                {
                    foreach (var fld in anyRow.GetFields().Where(fld => fld.FieldType != FieldType.Geometry))
                    {
                        resultTable.Columns.Add(new DataColumn(fld.Name, typeof(string)) { 
                                                Caption = fld.AliasName });
                    }
                }
                var addRow = resultTable.NewRow();
                foreach (var fld in anyRow.GetFields().Where(fld => fld.FieldType != FieldType.Geometry))
                {
                    addRow[fld.Name] = (anyRow[fld.Name] == null) ? string.Empty : anyRow[fld.Name].ToString();
                }
                resultTable.Rows.Add(addRow);
                bDefineColumns = false;
            }
        }
        lock (_lockSelectedFeaturesDataTable) _selectedFeaturesDataTable = resultTable;
    }).ContinueWith(t =>
    {
        if (t.Exception != null)
        {
            var aggException = t.Exception.Flatten();
            foreach (var exception in aggException.InnerExceptions)
                System.Diagnostics.Debug.WriteLine(exception.Message);
        }
    });
    NotifyPropertyChanged(() => SelectedFeatureDataTable);
}
```  

##Mapping Event Subscription

 Use the following code snippets to subscribe and unsubscribe to events that are found in the ArcGIS.Desktop.Mapping.Events namespace.

```cs
// change of the active map view 
ArcGIS.Desktop.Mapping.Events.ActiveMapViewChangedEvent.Subscribe(OnActiveMapViewChanged);
ArcGIS.Desktop.Mapping.Events.ActiveMapViewChangedEvent.Unsubscribe(OnActiveMapViewChanged);
...
private void OnActiveMapViewChanged(ActiveMapViewChangedEventArgs args)
{...}

// active panes initialized
ArcGIS.Desktop.Core.Events.ActivePaneInitializedEvent.Subscribe(OnActivePaneInitialized);
...
private void OnActivePaneInitialized (ActivePaneInitializedEventArgs args)
{...}
ActivePaneChangedEvent.Subscribe(OnActivePaneChanged);

// subscribe to the selection changed event ... that's when we refresh our features
MapSelectionChangedEvent.Subscribe(OnMapSelectionChanged);
...
private void OnMapSelectionChanged(MapSelectionChangedEventArgs args)
{...}
```

##Display FeatureLayers of current Active Map View in Dockpane combo box

WPF XAML: 
```XML
<ComboBox Grid.Column="1" ItemsSource="{Binding FeatureLayers}" 
          DisplayMemberPath="Name" SelectedItem="{Binding SelectedFeatureLayer}" />
```

```cs
private ObservableCollection<FeatureLayer> _featureLayers = new ObservableCollection<FeatureLayer>();
private readonly object _lockFeaturelayers = new object();

// Constructor code:
BindingOperations.EnableCollectionSynchronization(_featureLayers, _lockFeaturelayers);

// populate bound data
private async void GetFeatureLayers()
{
    //Get the active map view.
    var mapView = MapView.Active;
    if (mapView == null) return;
    await QueuedTask.Run(() =>
    {
        var featureLayers = mapView.Map.Layers.OfType<FeatureLayer>();
        lock (_lockFeaturelayers)
        {
            _featureLayers.Clear();
            foreach (var featureLayer in featureLayers) _featureLayers.Add(featureLayer);
        }
    }).ContinueWith(t =>
    {
        if (t.Exception != null)
        {
            var aggException = t.Exception.Flatten();
            foreach (var exception in aggException.InnerExceptions)
                System.Diagnostics.Debug.WriteLine(exception.Message);
        }
    });
    NotifyPropertyChanged(() => FeatureLayers);
    var firstFeatureLayer = FeatureLayers.FirstOrDefault();
    if (firstFeatureLayer != null) SelectedFeatureLayer = firstFeatureLayer;
}
```



