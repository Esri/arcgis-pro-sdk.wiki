
```
Language:      C#
Subject:       MapAuthoring
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          7/13/2015
ArcGIS Pro:    ArcGIS Pro 1.1
Visual Studio: Visual Studio 2013
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

##How to get a style in project
```cs
//Get all styles in the project
var styles = Project.Current.GetItems<StyleProjectItem>();

//Get a specific style in the project
StyleProjectItem style = styles.First(x => x.Name == "NameOfTheStyle");

```
  
##How to create a new style
```cs
//Full path for the new style file (.stylx) to be created
string styleToCreate = @"C:\Temp\NewStyle.stylx";
await Project.Current.CreateStyleAsync(styleToCreate);

```
  
##How to add a style to project
```cs
//For core ArcGIS Pro styles, just pass in the name of the style to add to the project
await Project.Current.AddStyleAsync("3D Vehicles");

//For custom styles, pass in the full path to the style file on disk
string customStyleToAdd = @"C:\Temp\CustomStyle.stylx";
await Project.Current.AddStyleAsync(customStyleToAdd);

```
  
##How to remove a style from project
```cs
//For core ArcGIS Pro styles, just pass in the name of the style to remove from the project
await Project.Current.RemoveStyleAsync("3D Vehicles");

//For custom styles, pass in the full path to the style file on disk
string customStyleToRemove = @"C:\Temp\CustomStyle.stylx";
await Project.Current.RemoveStyleAsync(customStyleToRemove);

```
  
##How to construct a point symbol of a specific color and size
```cs
CIMPointSymbol pointSymbol = await QueuedTask.Run<CIMPointSymbol>(() =>
    {
        return SymbolFactory.ConstructPointSymbol(ColorFactory.Red, 10.0);
    });

```
  
##How to construct a point symbol of a specific color, size and shape
```cs
CIMPointSymbol starPointSymbol = await QueuedTask.Run<CIMPointSymbol>(() =>
    {
        return SymbolFactory.ConstructPointSymbol(ColorFactory.Red, 10.0, SimpleMarkerStyle.Star);
    });

```
  
##How to construct a point symbol from a marker
```cs
//Construct the marker
CIMMarker marker = await QueuedTask.Run<CIMMarker>(() =>
    {
        return SymbolFactory.ConstructMarker(ColorFactory.Green, 8.0, SimpleMarkerStyle.Pushpin);
    });

CIMPointSymbol pointSymbolFromMarker = SymbolFactory.ConstructPointSymbol(marker);

```
  
##How to construct a point symbol from a file on disk
```cs
//Following file formats can be used to create the marker: DAE, 3DS, FLT, EMF, JPG, PNG, BMP, GIF
CIMMarker markerFromFile = await SymbolFactory.ConstructMarkerFromFileAsync(@"C:\Temp\fileName.dae");
CIMPointSymbol pointSymbolFromFile = SymbolFactory.ConstructPointSymbol(markerFromFile);

```
  
##How to construct a polygon symbol of specific color and fill style
```cs
CIMPolygonSymbol polygonSymbol = SymbolFactory.ConstructPolygonSymbol(ColorFactory.Red, SimpleFillStyle.Solid);

```
  
##How to construct a polygon symbol of specific color, fill style and outline
```cs
CIMStroke outline = SymbolFactory.ConstructStroke(ColorFactory.Blue, 2.0, SimpleLineStyle.Solid);
CIMPolygonSymbol fillWithOutline = SymbolFactory.ConstructPolygonSymbol(ColorFactory.Red, SimpleFillStyle.Solid, outline);

```
  
##How to construct a polygon symbol without an outline
```cs
CIMPolygonSymbol fillWithoutOutline = SymbolFactory.ConstructPolygonSymbol(ColorFactory.Red, SimpleFillStyle.Solid, null);

```
  
##How to construct a line symbol of specific color, size and line style
```cs
CIMLineSymbol lineSymbol = SymbolFactory.ConstructLineSymbol(ColorFactory.Blue, 4.0, SimpleLineStyle.Solid);

```
  
##How to construct a line symbol from a stroke
```cs
CIMStroke stroke = SymbolFactory.ConstructStroke(ColorFactory.Black, 2.0);
CIMLineSymbol lineSymbolFromStroke = SymbolFactory.ConstructLineSymbol(stroke);

```
  
##How to get symbol reference from a symbol
```cs
CIMPolygonSymbol symbol = SymbolFactory.ConstructPolygonSymbol(ColorFactory.Red);

//Get symbol reference from the symbol
CIMSymbolReference symbolReference = symbol.MakeSymbolReference();

```
  
##How to add a style item to a style
```cs
public Task AddStyleItemAsync(StyleProjectItem style, StyleItem itemToAdd)
{
    return QueuedTask.Run(() =>
    {
        if (style == null || itemToAdd == null)
            throw new System.ArgumentNullException();

        //Add the item to style
        style.AddItem(itemToAdd);
    });
}
```
  
##How to remove a style item from a style
```cs
public Task RemoveStyleItemAsync(StyleProjectItem style, StyleItem itemToRemove)
{
    return QueuedTask.Run(() =>
    {
        if (style == null || itemToRemove == null)
            throw new System.ArgumentNullException();

        //Remove the item from style
        style.RemoveItem(itemToRemove);
    });
}
```
  
##How to search for a specific item in a style
```cs
public Task<SymbolStyleItem> GetSymbolFromStyleAsync(StyleProjectItem style, string key)
{
    return QueuedTask.Run(() =>
    {
        if (style == null)
            throw new System.ArgumentNullException();

        //Search for a specific point symbol in style
        SymbolStyleItem item = (SymbolStyleItem)style.LookupItem(StyleItemType.PointSymbol, key);
        return item;
    });
}
```
  
##How to search for point symbols in a style
```cs
public Task<IList<SymbolStyleItem>> GetPointSymbolsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for point symbols
    return style.SearchSymbolsAsync(StyleItemType.PointSymbol, searchString);
}
```
  
##How to search for line symbols in a style
```cs
public Task<IList<SymbolStyleItem>> GetLineSymbolsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for line symbols
    return style.SearchSymbolsAsync(StyleItemType.LineSymbol, searchString);
}
```
  
##How to search for polygon symbols in a style
```cs
public Task<IList<SymbolStyleItem>> GetPolygonSymbolsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for polygon symbols
    return style.SearchSymbolsAsync(StyleItemType.PolygonSymbol, searchString);
}
```
  
##How to search for colors in a style
```cs
public Task<IList<ColorStyleItem>> GetColorsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for colors
    return style.SearchColorsAsync(searchString);
}
```
  
##How to search for color ramps in a style
```cs
public Task<IList<ColorRampStyleItem>> GetColorRampsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for color ramps
    return style.SearchColorRampsAsync(searchString);
}
```
  
##How to search for north arrows in a style
```cs
public Task<IList<NorthArrowStyleItem>> GetNorthArrowsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for north arrows
    return style.SearchNorthArrowsAsync(searchString);
}
```
  
##How to search for scale bars in a style
```cs
public Task<IList<ScaleBarStyleItem>> GetScaleBarsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for scale bars
    return style.SearchScaleBarsAsync(searchString);
}
```
  
##How to search for label placements in a style
```cs
public Task<IList<LabelPlacementStyleItem>> GetLabelPlacementsFromStyleAsync(StyleProjectItem style, string searchString)
{
    if (style == null)
        throw new System.ArgumentNullException();

    //Search for standard label placement
    return style.SearchLabelPlacementsAsync(StyleItemType.StandardLabelPlacement, searchString);
}
```
  
##How to set symbol for a feature layer symbolized with simple renderer
```cs
public Task SetFeatureLayerSymbolAsync(FeatureLayer ftrLayer, CIMSymbol symbolToApply)
{
    if (ftrLayer == null || symbolToApply == null)
        throw new System.ArgumentNullException();

    return QueuedTask.Run(() => {

        //Get simple renderer from the feature layer
        CIMSimpleRenderer currentRenderer = ftrLayer.GetRenderer() as CIMSimpleRenderer;
        if (currentRenderer == null)
            return;

        //Set symbol's real world setting to be the same as that of the feature layer
        symbolToApply.SetRealWorldUnits(ftrLayer.UsesRealWorldSymbolSizes);

        //Update the symbol of the current simple renderer
        currentRenderer.Symbol = symbolToApply.MakeSymbolReference();
        //Update the feature layer renderer
        ftrLayer.SetRenderer(currentRenderer);
    });
}

```
  
##How to apply a symbol from style to a feature layer
```cs
public Task SetFeatureLayerSymbolFromStyleItemAsync(FeatureLayer ftrLayer, SymbolStyleItem symbolItem)
{
    if (ftrLayer == null || symbolItem == null)
        throw new System.ArgumentNullException();

    return QueuedTask.Run(() =>
    {
        //Get simple renderer from the feature layer
        CIMSimpleRenderer currentRenderer = ftrLayer.GetRenderer() as CIMSimpleRenderer;
        if (currentRenderer == null)
            return;
        //Get symbol from the SymbolStyleItem
        CIMSymbol symbol = symbolItem.Symbol;

        //Set symbol's real world setting to be the same as that of the feature layer
        symbol.SetRealWorldUnits(ftrLayer.UsesRealWorldSymbolSizes);

        //Update the symbol of the current simple renderer
        currentRenderer.Symbol = symbol.MakeSymbolReference();
        //Update the feature layer renderer
        ftrLayer.SetRenderer(currentRenderer);
    });
}

```
  
##Get the active map
```cs
Map map = MapView.Active.Map;
```
  
##Create a new map with a default basemap layer
```cs
await QueuedTask.Run(() =>
      {
  var map = MapFactory.CreateMap(mapName, basemap: Basemap.ProjectDefault);
  //TODO: use the map...

      });

```
  
##Find a map within a project and open it
```cs
public static async Task<Map> FindOpenExistingMapAsync(string mapName) {
    return await QueuedTask.Run(async () => {
        Map map = null;
        Project proj = Project.Current;

        //Finding the first project item with name matches with mapName
        MapProjectItem mpi =
            proj.GetItems<MapProjectItem>()
                .FirstOrDefault(m => m.Name.Equals(mapName, StringComparison.CurrentCultureIgnoreCase));
        if (mpi != null) {
            map = mpi.GetMap();
            //Opening the map in a mapview
            await ProApp.Panes.CreateMapPaneAsync(map);
        }
        return map;
    });

}
```
  
##Open a webmap
```cs
Map map = null;

//Assume we get the selected webmap from the Project pane's Portal tab
if (Project.Current.SelectedItems.Count > 0) {
    if (MapFactory.CanCreateMapFrom(Project.Current.SelectedItems[0])) {
        map = await MapFactory.CreateMapAsync(Project.Current.SelectedItems[0]);
        await ProApp.Panes.CreateMapPaneAsync(map);
    }
}

```
  
##Get Map Panes
```cs
public static IEnumerable<IMapPane> GetMapPanes() {
    //Sorted by Map Uri
    return ProApp.Panes.OfType<IMapPane>().OrderBy((mp) => mp.MapView.Map.URI ?? mp.MapView.Map.Name);
}
```
  
##Get The Unique List of Maps From the Map Panes
```cs
public static IReadOnlyList<Map> GetMapsFromMapPanes()
{
    //Gets the unique list of Maps from all the MapPanes.
    //Note: The list of maps retrieved from the MapPanes
    //maybe less than the total number of Maps in the project.
    //It depends on what maps the user has actually opened.
    var mapPanes = ProApp.Panes.OfType<IMapPane>()
                .GroupBy((mp) => mp.MapView.Map.URI).Select(grp => grp.FirstOrDefault());
    List<Map> uniqueMaps = new List<Map>();
    foreach (var pane in mapPanes)
        uniqueMaps.Add(pane.MapView.Map);
    return uniqueMaps;
}
```
  
##Find a layers using partial name search
```cs
Map map = MapView.Active.Map;
IEnumerable<Layer> matches = map.GetLayersAsFlattenedList().Where(l => l.Name.IndexOf(partialName, StringComparison.CurrentCultureIgnoreCase) >= 0);

```
  
##Create and add a layer to the active map
```cs
/*
* string url = @"c:\data\project.gdb\DEM";  //Raster dataset from a FileGeodatabase
* string url = @"c:\connections\mySDEConnection.sde\roads";  //FeatureClass of a SDE
* string url = @"c:\connections\mySDEConnection.sde\States\roads";  //FeatureClass within a FeatureDataset from a SDE
* string url = @"c:\data\roads.shp";  //Shapefile
* string url = @"c:\data\imagery.tif";  //Image from a folder
* string url = @"c:\data\mySDEConnection.sde\roads";  //.lyrx or .lpkx file
* string url = @"http://sampleserver1.arcgisonline.com/ArcGIS/rest/services/Demographics/ESRI_Census_USA/MapServer";  //map service
* string url = @"http://sampleserver6.arcgisonline.com/arcgis/rest/services/NapervilleShelters/FeatureServer/0";  //FeatureLayer off a map service or feature service
*/
string url = @"c:\data\project.gdb\roads";  //FeatureClass of a FileGeodatabase

Uri uri = new Uri(url);
await QueuedTask.Run(() => LayerFactory.CreateLayer(uri, MapView.Active.Map));

```
  
##Create a feature layer with class breaks renderer with defaults
```cs
await QueuedTask.Run(() => 
  LayerFactory.CreateFeatureLayer(
    new Uri(@"c:\data\countydata.gdb\counties"),
    MapView.Active.Map,
    layerName: "Population Density (sq mi) Year 2010",
    rendererDefinition: new GraduatedColorsRendererDefinition("POP10_SQMI")
  )
);
```
  
##Create a feature layer with class breaks renderer
```cs

       string colorBrewerSchemesName = "ColorBrewer Schemes (RGB)";
       StyleProjectItem style = Project.Current.GetItems<StyleProjectItem>().First(s => s.Name == colorBrewerSchemesName);
       string colorRampName = "Greens (Continuous)";
       IList<ColorRampStyleItem> colorRampList = await style.SearchColorRampsAsync(colorRampName);
       ColorRampStyleItem colorRamp = colorRampList[0];

       await QueuedTask.Run(() =>
       {
         GraduatedColorsRendererDefinition gcDef = new GraduatedColorsRendererDefinition()
         {
           ClassificationField = "CROP_ACR07",
           ClassificationMethod = ArcGIS.Core.CIM.ClassificationMethod.NaturalBreaks,
           BreakCount = 6,
           ColorRamp = colorRamp.ColorRamp,
           SymbolTemplate = SymbolFactory.ConstructPolygonSymbol(
                             ColorFactory.Green, SimpleFillStyle.Solid, null).MakeSymbolReference(),
           ExclusionClause = "CROP_ACR07 = -99",
           ExclusionSymbol = SymbolFactory.ConstructPolygonSymbol(
                             ColorFactory.Red, SimpleFillStyle.Solid, null).MakeSymbolReference(),
           ExclusionLabel = "No yield",
         };

         LayerFactory.CreateFeatureLayer(new Uri(@"c:\Data\CountyData.gdb\Counties"), 
             MapView.Active.Map, layerName: "Crop", rendererDefinition: gcDef);
       });
     
```
  
##Set unique value renderer to the selected feature layer of the active map
```cs
await QueuedTask.Run(() => {
      String[] fields = new string[] { "Type" }; //field to be used to retrieve unique values
      CIMPointSymbol pointSym = SymbolFactory.ConstructPointSymbol(
                ColorFactory.Green, 16.0, SimpleMarkerStyle.Pushpin);  //construting a point symbol as a template symbol
      CIMSymbolReference symbolPointTemplate = pointSym.MakeSymbolReference();

      //constructing rederer definition for unique value renderer
      UniqueValueRendererDefinition uniqueValueRendererDef = new UniqueValueRendererDefinition(fields, symbolPointTemplate);

      //creating a unique value renderer
    var flyr = MapView.Active.GetSelectedLayers()[0] as FeatureLayer;
      CIMUniqueValueRenderer uniqueValueRenderer = (CIMUniqueValueRenderer)flyr.CreateRenderer(uniqueValueRendererDef);

      //setting the renderer to the feature layer
      flyr.SetRenderer(uniqueValueRenderer);
  });
```
  
##Create a query layer
```cs
await QueuedTask.Run(() =>
{
  Map map = MapView.Active.Map;
  Geodatabase geodatabase = new Geodatabase(@"C:\Connections\mySDE.sde");
  CIMSqlQueryDataConnection sqldc = new CIMSqlQueryDataConnection()
  {
    WorkspaceConnectionString = geodatabase.GetConnectionString(),
    GeometryType = esriGeometryType.esriGeometryPolygon,
    OIDFields = "OBJECTID",
    Srid = "102008",
    SqlQuery = "select * from MySDE.dbo.STATES"
  };
  FeatureLayer flyr = (FeatureLayer)LayerFactory.CreateLayer(sqldc, map, layerName: "States");
});
```
  
##Change Geodatabase Version of layers off a specified version in a map using version name
```cs
await QueuedTask.Run(() =>
      {
//Getting the current version name from the first feature layer of the map
FeatureLayer flyr = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault();  //first feature layer
Datastore dataStore = flyr.GetFeatureClass().GetDatastore();  //getting datasource
Geodatabase geodatabase = dataStore as Geodatabase; //casting to Geodatabase
if (geodatabase == null)
    return;

VersionManager versionManager = geodatabase.GetVersionManager();
String currentVersionName = versionManager.GetCurrentVersion().GetName();

//Getting all available versions except the current one
IEnumerable<ArcGIS.Core.Data.Version> versions = versionManager.GetVersions().Where(v => !v.GetName().Equals(currentVersionName, StringComparison.CurrentCultureIgnoreCase));

//Assuming there is at least one other version we pick the first one from the list
ArcGIS.Core.Data.Version toVersion = versions.FirstOrDefault();
if (toVersion != null) {
    //Changing version
    MapView.Active.Map.ChangeVersion(currentVersionName, toVersion.GetName());
}
      });
```
  
##Change Geodatabase Version of layers off a specified version in a map
```cs
await QueuedTask.Run(() =>
      {
//Getting the current version name from the first feature layer of the map
FeatureLayer flyr = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault();  //first feature layer
Datastore dataStore = flyr.GetFeatureClass().GetDatastore();  //getting datasource
Geodatabase geodatabase = dataStore as Geodatabase; //casting to Geodatabase
if (geodatabase == null)
    return;

VersionManager versionManager = geodatabase.GetVersionManager();
ArcGIS.Core.Data.Version currentVersion = versionManager.GetCurrentVersion();

//Getting all available versions except the current one
IEnumerable<ArcGIS.Core.Data.Version> versions = versionManager.GetVersions().Where(v => !v.GetName().Equals(currentVersion.GetName(), StringComparison.CurrentCultureIgnoreCase));

//Assuming there is at least one other version we pick the first one from the list
ArcGIS.Core.Data.Version toVersion = versions.FirstOrDefault();
if (toVersion != null) {
    //Changing version
    MapView.Active.Map.ChangeVersion(currentVersion, toVersion);
}
      });
```
  
##Querying a feature layer
```cs
var count = await QueuedTask.Run(() =>
{
    QueryFilter qf = new QueryFilter() {
        WhereClause = "Class = 'city'"
    };

    //Getting the first selected feature layer of the map view
    var flyr = (FeatureLayer)MapView.Active.GetSelectedLayers().OfType<FeatureLayer>().FirstOrDefault();
    RowCursor rows = flyr.Search(qf);//execute

    //Looping through to count
    int i = 0;
    while (rows.MoveNext()) i++;

    return i;
});
MessageBox.Show(String.Format("Total features that matched the search criteria: {0}", count));

```
  
##Create a raster layer
```cs
string url = @"C:\Images\Italy.tif";
RasterLayer rasterLayer = (RasterLayer)LayerFactory.CreateLayer(new Uri(url), aMap);
```
  
##Update the raster colorizer on a raster layer
```cs
// Get the colorizer from the raster layer
CIMRasterColorizer rasterColorizer = rasterLayer.GetColorizer();
// Update raster colorizer properties
rasterColorizer.Brightness = 10;
rasterColorizer.Contrast = -5;
rasterColorizer.ResamplingType = RasterResamplingType.NearestNeighbor;
// Update the raster layer with the changed colorizer
rasterLayer.SetColorizer(rasterColorizer);
```
  
##Update the RGB colorizer on a raster layer
```cs
// Get the colorizer from the raster layer
CIMRasterColorizer rColorizer = rasterLayer.GetColorizer();
// Check if the colorizer is an RGB colorizer
if (rColorizer is CIMRasterRGBColorizer)
{
    CIMRasterRGBColorizer rasterRGBColorizer = (CIMRasterRGBColorizer)rColorizer;
    // Update RGB colorizer properties
    rasterRGBColorizer.StretchType = RasterStretchType.ESRI;
    // Update the raster layer with the changed colorizer
    rasterLayer.SetColorizer((CIMRasterColorizer)rasterRGBColorizer);
}
```
  
##Create a mosaic layer
```cs
string url = @"C:\Images\countries.gdb\Italy";
MosaicLayer mosaicLayer = (MosaicLayer)LayerFactory.CreateLayer(new Uri(url), aMap);
```
  
##Update the sort order (mosaic method) on a mosaic layer
```cs
// Get the Image sub-layer of the mosaic
ImageServiceLayer mosaicImageSubLayer = (ImageServiceLayer)mosaicLayer.GetImageLayer();
// Get the mosaic rule
CIMMosaicRule mosaicingRule = mosaicImageSubLayer.GetMosaicRule();
// Set the Mosaic Method to Center
mosaicingRule.MosaicMethod = RasterMosaicMethod.Center;
// Update the mosaic with the changed mosaic rule
mosaicImageSubLayer.SetMosaicRule(mosaicingRule);
```
  
##Update the resolve overlap (mosaic operator) on a mosaic layer
```cs
// Get the Image sub-layer of the mosaic
ImageServiceLayer mosaicImageSublayer = (ImageServiceLayer)mosaicLayer.GetImageLayer();
// Get the mosaic rule
CIMMosaicRule mosaicRule = mosaicImageSublayer.GetMosaicRule();
// Set the Mosaic Operator to Mean
mosaicRule.MosaicOperatorType = RasterMosaicOperatorType.Mean;
// Update the mosaic with the changed mosaic rule
mosaicImageSublayer.SetMosaicRule(mosaicRule);
```
  
##Create an image service layer
```cs
string url = @"http://imagery.arcgisonline.com/arcgis/services/LandsatGLS/GLS2010_Enhanced/ImageServer";
ImageServiceLayer isLayer = (ImageServiceLayer)LayerFactory.CreateLayer(new Uri(url), aMap);
```
  
##Update the raster colorizer on an image service layer
```cs
// Get the colorizer from the image service layer
CIMRasterColorizer rasterColorizer = isLayer.GetColorizer();
// Update the colorizer properties
rasterColorizer.Brightness = 10;
rasterColorizer.Contrast = -5;
rasterColorizer.ResamplingType = RasterResamplingType.NearestNeighbor;
// Update the image service layer with the changed colorizer
isLayer.SetColorizer(rasterColorizer);
```
  
##Update the RGB colorizer on an image service layer
```cs
// Get the colorizer from the image service layer
CIMRasterColorizer rColorizer = isLayer.GetColorizer();
// Check if the colorizer is an RGB colorizer
if (rColorizer is CIMRasterRGBColorizer)
{
    CIMRasterRGBColorizer rasterRGBColorizer = (CIMRasterRGBColorizer)isLayer.GetColorizer();
    // Update RGB colorizer properties
    rasterRGBColorizer.StretchType = RasterStretchType.ESRI;
    // Update the image service layer with the changed colorizer
    isLayer.SetColorizer((CIMRasterColorizer)rasterRGBColorizer);
}
```
  
##Update the sort order (mosaic method) on an image service layer
```cs
// Get the mosaic rule of the image service
CIMMosaicRule mosaicRule = isLayer.GetMosaicRule();
// Set the Mosaic Method to Center
mosaicRule.MosaicMethod = RasterMosaicMethod.Center;
// Update the image service with the changed mosaic rule
isLayer.SetMosaicRule(mosaicRule);
```
  
##Update the resolve overlap (mosaic operator) on an image service layer
```cs
// Get the mosaic rule of the image service
CIMMosaicRule mosaicingRule = isLayer.GetMosaicRule();
// Set the Mosaic Operator to Mean
mosaicingRule.MosaicOperatorType = RasterMosaicOperatorType.Mean;
// Update the image service with the changed mosaic rule
isLayer.SetMosaicRule(mosaicingRule);
```
  
##Update a map's basemap layer
```cs
aMap.SetBasemapLayers(Basemap.Gray);
```
  
##Remove basemap layer from a map
```cs
aMap.SetBasemapLayers(Basemap.None);
```
  
##Find a layer
```cs
IReadOnlyList<Layer> layers = aMap.FindLayers("cities", true);
```
  
##Get a list of layers filtered by layer type from a map
```cs
List<FeatureLayer> featureLayerList = aMap.GetLayersAsFlattenedList().OfType<FeatureLayer>().ToList();
```
  
##Find a standalone table
```cs
IReadOnlyList<StandaloneTable> tables = aMap.FindStandaloneTables("addresses");
```
  


<!-- Manually modify page only after this tag -->
