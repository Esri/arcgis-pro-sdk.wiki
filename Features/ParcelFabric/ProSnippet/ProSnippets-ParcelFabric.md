  
```
Language:              C#  
Subject:               ParcelFabric  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          esri, http://www.esri.com  
Date:                  7/9/2020  
ArcGIS Pro:            2.6  
Visual Studio:         2017, 2019  
.NET Target Framework: 4.8  
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

### Get the active record
```cs
await QueuedTask.Run( () =>
{
  var layers = MapView.Active.Map.GetLayersAsFlattenedList();
  var myParcelFabricLayer = layers.FirstOrDefault(l => l is ParcelLayer) as ParcelLayer;
  var theActiveRecord = myParcelFabricLayer.GetActiveRecord();
  if (theActiveRecord == null)
  {
    System.Windows.MessageBox.Show("There is no Active Record. Please set the active record and try again.",
              "Getting the Active Record");
    return;
  }
});
```
  
### Set the active record
```cs
await QueuedTask.Run( async () =>
{
  var layers = MapView.Active.Map.GetLayersAsFlattenedList();
  var myParcelFabricLayer = layers.FirstOrDefault(l => l is ParcelLayer) as ParcelLayer;
  string sExistingRecord = "MyRecordName";
  if (!await myParcelFabricLayer.SetActiveRecordAsync(sExistingRecord))
  {
    MessageBox.Show("The active record could not be set.", "Set Active Record");
    return;
  }
});
```
  
### Create a new record
```cs
await QueuedTask.Run( async () =>
{
  var myParcelFabricLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<ParcelLayer>().FirstOrDefault();

  string sNewRecordName = "myNewRecord";
  Dictionary<string, object> RecordAttributes = new Dictionary<string, object>();

  var recordsLayer = await myParcelFabricLayer.GetParcelSubLayerAsync(ParcelSubLayerType.Records);

  var editOper = new EditOperation()
  {
    Name = "Create Parcel Fabric Record",
    ProgressMessage = "Create Parcel Fabric Record...",
    ShowModalMessageAfterFailure = true,
    SelectNewFeatures = false,
    SelectModifiedFeatures = false
  };

  RecordAttributes.Add("Name", sNewRecordName);
  var editRowToken = editOper.CreateEx(recordsLayer, RecordAttributes);
  RowHandle rowHandle = new RowHandle(editRowToken);

  if (!editOper.Execute())
    return;

  long lOid = rowHandle.ObjectID.Value;
  Guid guid = rowHandle.GlobalID.Value;
  await myParcelFabricLayer.SetActiveRecordAsync(guid);

});
```
  
### Copy standard line features into a parcel type
```cs
await QueuedTask.Run( async () =>
{
  // check for selected layer
  if (MapView.Active.GetSelectedLayers().Count == 0)
  {
    System.Windows.MessageBox.Show("Please select a target parcel polygon layer in the table of contents", "Copy Line Features To");
    return;
  }

  //first get the feature layer that's selected in the table of contents
  var destPolygonL = MapView.Active.GetSelectedLayers().First() as FeatureLayer; //a parcel polygon feature layer
  var fcDefinition = destPolygonL.GetFeatureClass().GetDefinition();
  GeometryType geomType = fcDefinition.GetShapeType();
  if (geomType != GeometryType.Polygon)
  {
    System.Windows.MessageBox.Show("Please select a target parcel polygon layer in the table of contents", "Copy Line Features To");
    return;
  }

  if (! await destPolygonL.IsControlledByParcelFabric(ParcelFabricType.ParcelFabric))
  {
    System.Windows.MessageBox.Show("Please select a target parcel polygon layer in the table of contents", "Copy Line Features To");
    return;
  }

  var srcFeatLyr = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == "Lines");
  var myParcelFabricLayer = MapView.Active.Map.GetLayersAsFlattenedList().OfType<ParcelLayer>().FirstOrDefault();

  string destLineLyrName1 = destPolygonL.Name + "_Lines";
  string destLineLyrName2 = destPolygonL.Name + " Lines";
  string destLineLyrName3 = destPolygonL.Name + "Lines";

  var destLineL = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == destLineLyrName1);
  if (destLineL == null)
    destLineL = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == destLineLyrName2);

  if (destLineL == null)
    destLineL = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == destLineLyrName3);

  if (myParcelFabricLayer == null || destLineL == null || destPolygonL == null)
    return;

  if (!await destLineL.IsControlledByParcelFabric(ParcelFabricType.ParcelFabric))
    return;

  var theActiveRecord = myParcelFabricLayer.GetActiveRecord();

  if (theActiveRecord == null)
  {
    System.Windows.MessageBox.Show("There is no Active Record. Please set the active record and try again.", "Copy Line Features To");
    return;
  }
  //add the standard feature line layers source, and their feature ids to a new KeyValuePair
  var ids = new List<long>((srcFeatLyr as FeatureLayer).GetSelection().GetObjectIDs());

  if (ids.Count == 0)
  {
    System.Windows.MessageBox.Show("No selected lines were found. Please select line features and try again.", "Copy Line Features To");
    return;
  }
  var editOper = new EditOperation()
  {
    Name = "Copy Line Features To Parcel Type",
    ProgressMessage = "Copy Line Features To Parcel Type...",
    ShowModalMessageAfterFailure = true,
    SelectNewFeatures = true,
    SelectModifiedFeatures = false
  };

  editOper.CopyLineFeaturesToParcelType(srcFeatLyr, ids, destLineL, destPolygonL);
});
```
  
### Copy parcel lines to a parcel type
```cs
var theActiveRecord = myParcelFabricLayer.GetActiveRecord();

if (theActiveRecord == null)
{
  System.Windows.MessageBox.Show("There is no Active Record. Please set the active record and try again.", "Copy Line Features To");
  return;
}

var editOper = new EditOperation()
{
  Name = "Copy Lines To Parcel Type",
  ProgressMessage = "Copy Lines To Parcel Type ...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};

var ids = new List<long>(srcParcelFeatLyr.GetSelection().GetObjectIDs());

if (ids.Count == 0)
{
  System.Windows.MessageBox.Show("No selected parcels found. Please select parcels and try again.", "Copy Parcel Lines To");
  return;
}
//add the standard feature line layers source, and their feature ids to a new KeyValuePair
var kvp = new KeyValuePair<MapMember, List<long>>(srcParcelFeatLyr, ids);
var sourceParcelFeatures = new List<KeyValuePair<MapMember, List<long>>> { kvp };
ParcelEditToken peToken = editOper.CopyParcelLinesToParcelType(myParcelFabricLayer, sourceParcelFeatures, destLineL, destPolygonL, null, true, false, true);
var createdIDsSelectionSet = peToken.CreatedFeatures;
editOper.Execute();
```
  
### Assign features to active record
```cs
var guid = theActiveRecord.Guid;
var editOper= new EditOperation()
{
  Name = "Assign Features to Record",
  ProgressMessage = "Assign Features to Record...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};
//add parcel type layers and their feature ids to a new KeyValuePair
var ids = new List<long>(srcFeatLyr.GetSelection().GetObjectIDs());
var kvp = new KeyValuePair<MapMember, List<long>>(srcFeatLyr, ids);
var sourceFeatures = new List<KeyValuePair<MapMember, List<long>>> { kvp };

editOper.AssignFeaturesToRecord(myParcelFabricLayer, sourceFeatures, guid, ParcelRecordAttribute.CreatedByRecord); 
editOper.Execute();
```
  
### Create parcel seeds
```cs
var guid = theActiveRecord.Guid;
var editOper = new EditOperation()
{
  Name = "Create Parcel Seeds",
  ProgressMessage = "Create Parcel Seeds...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};

editOper.CreateParcelSeeds(myParcelFabricLayer, MapView.Active.Extent, guid);
editOper.Execute();
```
  
### Build parcels
```cs
var editOper = new EditOperation()
{
  Name = "Build Parcels",
  ProgressMessage = "Build Parcels...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = true
};
editOper.BuildParcelsByRecord(myParcelFabricLayer, guid);
editOper.Execute();
```
  
### Duplicate parcels
```cs
//get the polygon layer from the parcel fabric layer type, in this case a layer called Tax
var targetFeatLyr = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == "Tax") as FeatureLayer;
var ids = new List<long>(sourcePolygonL.GetSelection().GetObjectIDs());

if (ids.Count == 0)
{
  System.Windows.MessageBox.Show("No selected parcels found. Please select parcels and try again.", "Copy Parcel Lines To");
  return;
}

//add polygon layers and the feature ids to be duplicated to a new KeyValuePair
var kvp = new KeyValuePair<MapMember, List<long>>(sourcePolygonL, ids);
var sourceFeatures = new List<KeyValuePair<MapMember, List<long>>> { kvp };
var theActiveRecord = myParcelFabricLayer.GetActiveRecord();

if (theActiveRecord == null)
{
  System.Windows.MessageBox.Show("There is no Active Record. Please set the active record and try again.", "Copy Line Features To");
  return;
}

Guid guid=theActiveRecord.Guid;
var editOper  = new EditOperation()
{
  Name = "Duplicate Parcels",
  ProgressMessage = "Duplicate Parcels...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};
editOper.DuplicateParcels(myParcelFabricLayer, sourceFeatures, guid, targetFeatLyr, -1);
editOper.Execute();
```
  
### Set parcels historic
```cs
MapMember mapMemberSource = destPolygonL as MapMember; //a parcel polygon feature layer
var ids = new List<long>(destPolygonL.GetSelection().GetObjectIDs()); 
//add polygon layers and the feature ids to be made historic to a new KeyValuePair
var kvp = new KeyValuePair<MapMember, List<long>>(mapMemberSource, ids);
var sourceFeatures = new List<KeyValuePair<MapMember, List<long>>> { kvp };

Guid guid = theActiveRecord.Guid;
var editOper = new EditOperation()
{
  Name = "Set Parcels Historic",
  ProgressMessage = "Set Parcels Historic...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};

editOper.UpdateParcelHistory(myParcelFabricLayer, sourceFeatures, guid, true);
editOper.Execute();
```
  
### Change parcel type
```cs
var targetFeatLyr = MapView.Active.Map.GetLayersAsFlattenedList().OfType<FeatureLayer>().FirstOrDefault(l => l.Name == "Tax"); //the target parcel polygon feature layer

if (myParcelFabricLayer == null || sourcePolygonL == null)
  return;

//add polygon layers and the feature ids to change the type on to a new KeyValuePair
var ids = new List<long>(sourcePolygonL.GetSelection().GetObjectIDs());
var kvp = new KeyValuePair<MapMember, List<long>>(sourcePolygonL, ids);
var sourceFeatures = new List<KeyValuePair<MapMember, List<long>>> { kvp };

var editOper = new EditOperation()
{
  Name = "Change Parcel Type",
  ProgressMessage = "Change Parcel Type...",
  ShowModalMessageAfterFailure = true,
  SelectNewFeatures = true,
  SelectModifiedFeatures = false
};

editOper.ChangeParcelType(myParcelFabricLayer, sourceFeatures, targetFeatLyr, -1);
editOper.Execute();
```
  
### Check if a layer has a parcel fabric source
```cs
var myTestLayer = MapView.Active.GetSelectedLayers().First();

bool bIsProFabric = await myTestLayer.IsControlledByParcelFabric(ParcelFabricType.ParcelFabric);
bool bIsArcMapFabric = await myTestLayer.IsControlledByParcelFabric(ParcelFabricType.ParcelFabricForArcMap);

if (bIsProFabric)
  MessageBox.Show("This is a layer controlled by a Pro Parcel Fabric");
else if (bIsArcMapFabric)
  MessageBox.Show("This is a layer from a Parcel Fabric For ArcMap");
else
  MessageBox.Show("This layer is not a fabric layer.");

if (bIsArcMapFabric && bIsProFabric)
  MessageBox.Show("This should not be possible.");
```
  


<!-- Manually modify page only after this tag -->
