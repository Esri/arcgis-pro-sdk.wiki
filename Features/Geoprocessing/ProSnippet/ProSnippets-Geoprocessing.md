  
```
Language:              C#  
Subject:               Geoprocessing  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          esri, http://www.esri.com  
Date:                  6/25/2018  
ArcGIS Pro:            2.2  
Visual Studio:         2015, 2017  
.NET Target Framework: 4.6.1  
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

## How to execute a Model tool
```cs
// get the model tool's parameter syntax from the model's help 
string input_roads = @"C:\data\Input.gdb\PlanA_Roads";
string buff_dist_field = "Distance";   // use values from a field
string input_vegetation = @"C:\data\Input.gdb\vegtype";
string output_data = @"C:\data\Output.gdb\ClippedFC2";

// the model name is ExtractVegetation
string tool_path = @"C:\data\MB\Models.tbx\ExtractVegetation";

var args = Geoprocessing.MakeValueArray(input_roads, buff_dist_field, input_vegetation, output_data);

var result = Geoprocessing.ExecuteToolAsync(tool_path, args);
```
  
## Set Geoprocessing extent environment
```cs
var parameters = Geoprocessing.MakeValueArray(@"C:\data\data.gdb\HighwaysUTM11", @"C:\data\data.gdb\Highways_extent");
var ext = Geoprocessing.MakeEnvironmentArray(extent: "460532 3773964 525111 3827494");
var gp_result = await Geoprocessing.ExecuteToolAsync("management.CopyFeatures", parameters, ext);
```
  
## Open a script tool dialog in Geoprocessing pane
```cs
string input_data = @"C:\data\data.gdb\Population";
string out_pdf = @"C:\temp\Reports.pdf";
string field_name = "INCOME";
// use defaults for other parameters - no need to pass any value
var arguments = Geoprocessing.MakeValueArray(input_data, out_pdf, field_name);

string toolpath = @"C:\data\WorkflowTools.tbx\MakeHistogram";

Geoprocessing.OpenToolDialog(toolpath, args);
```
  
## Get Geoprocessing project items
```cs
var gpItems = CoreModule.CurrentProject.Items.OfType<GeoprocessingProjectItem>();

// go through all the available toolboxes
foreach (var gpItem in gpItems)
{
  var itemsInsideToolBox = gpItem.GetItems();

  // then for each toolbox list the tools inside
  foreach (var toolItem in itemsInsideToolBox)
  {
    string newTool = String.Join(";", new string[] { toolItem.Path, toolItem.Name });
    // do something with the newTool
    // for example, add to a list to track or use them later
  }
}
```
  
## Stop a featureclass created with GP from automatically adding to the map
```cs
var GPresult = Geoprocessing.ExecuteToolAsync(tool_path, args, null, null, null, GPExecuteToolFlags.None);
```
  
## Multi Ring Buffer
```cs
//The data referenced in this snippet can be downloaded from the arcgis-pro-sdk-community-samples repo
//https://github.com/Esri/arcgis-pro-sdk-community-samples
protected async Task<string> CreateRings(EditingTemplate currentTemplate)
{
    var valueArray = await QueuedTask.Run(() =>
    {
        return Geoprocessing.MakeValueArray(currentTemplate.MapMember.Name,
             @"C:\Data\FeatureTest\FeatureTest.gdb\Points_MultipleRingBuffer",
             new List<string> { "1000", "2000" }, "Meters", "Distance",
             "ALL", "FULL");
    });
    IGPResult gpResult = await Geoprocessing.ExecuteToolAsync("Analysis.MultipleRingBuffer", valueArray);
    return string.IsNullOrEmpty(gpResult.ReturnValue)
         ? $@"Error in gp tool: {gpResult.ErrorMessages}"
         : $@"Ok: {gpResult.ReturnValue}";
}
```
  


<!-- Manually modify page only after this tag -->
