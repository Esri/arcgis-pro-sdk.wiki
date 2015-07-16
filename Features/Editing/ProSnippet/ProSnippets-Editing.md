
```
Language:      C#
Subject:       Editing
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          7/13/2015
ArcGIS Pro:    ArcGIS Pro 1.1
Visual Studio: Visual Studio 2013
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

##Find edit template by name on a layer
```cs
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
  //get the templates
  var map = ArcGIS.Desktop.Mapping.MapView.Active.Map;
  var mainTemplate = map.FindLayers("main").First().GetTemplate("Distribution");
  var mhTemplate = map.FindLayers("Manhole").First().GetTemplate("Active");
});
```
  
##Create a feature using the current template
```cs
var myTemplate = ArcGIS.Desktop.Editing.Templates.EditingTemplate.Current;
var myGeometry = _geometry;

//Create edit operation and execute
var op = new ArcGIS.Desktop.Editing.EditOperation();
op.Name = "Create my feature";
op.Create(myTemplate, myGeometry);
op.Execute();
```
  
##Create feature from modified inspector
```cs
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
  //Create new feature from an existing inspector (copying the feature)
  var op = new ArcGIS.Desktop.Editing.EditOperation();
  op.Name = "Create from insp";
  op.Create(insp.MapMember, insp.ToDictionary(a => a.FieldName, a => a.CurrentValue));
  op.Execute();
});
```
  
##Create features from a CSV file
```cs
//Run on MCT
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
  //Create the edit operation
  var createOperation = new ArcGIS.Desktop.Editing.EditOperation();
  createOperation.Name = "Generate points";
  createOperation.SelectNewFeatures = false;

  //Loop through csv data
  foreach (var item in csvData)
  {
    //Create the point geometry
    ArcGIS.Core.Geometry.MapPoint newMapPoint = ArcGIS.Core.Geometry.MapPointBuilder.CreateMapPoint(item.X, item.Y);

    // include the attributes via a dictionary
    var atts = new Dictionary<string, object>();
    atts.Add("StopOrder", item.StopOrder);
    atts.Add("FacilityID", item.FacilityID);
    atts.Add("Shape", newMapPoint);   // I know the shape field is called Shape - but dont assume

    // queue feature creation
    createOperation.Create(layer, atts);
  }

  // execute the edit (feature creation) operation
  return createOperation.Execute();
});
```
  
##Search for layer features and update a field
```cs
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
  //find layer
  var disLayer = ArcGIS.Desktop.Mapping.MapView.Active.Map.FindLayers("Distribution mains").FirstOrDefault() as BasicFeatureLayer;

  //Search by attribute
  var queryFilter = new ArcGIS.Core.Data.QueryFilter();
  queryFilter.WhereClause = "CONTRACTOR = 'KCGM'";
  var rc = disLayer.Search(queryFilter);

  //Create list of oids to update
  var oidSet = new List<long>();
  while (rc.MoveNext()) {oidSet.Add(rc.Current.GetObjectID());}

  //Create edit operation and update
  var op = new ArcGIS.Desktop.Editing.EditOperation();
  op.Name = "Update date";
  var insp = new ArcGIS.Desktop.Editing.Attributes.Inspector();
  insp.Load(disLayer, oidSet);
  insp["InspDate"] = "9/21/2013";
  op.Modify(insp);
  op.Execute();
});
```
  


<!-- Manually modify page only after this tag -->
