  
```
Language:              C#  
Subject:               Workflow Manager  
Contributor:           ArcGIS Pro SDK Team <arcgisprosdk@esri.com>  
Organization:          esri, http://www.esri.com  
Date:                  6/23/2017  
ArcGIS Pro:            2.0  
Visual Studio:         2015, 2017  
.NET Target Framework: 4.6.1  
```

<!-- Auto generated page: manually modify below after the Manually Modify comment tag -->

## How to get managers objects
```cs
// WorkflowModule.GetManager returns a manager of the type specified
// keyword is currently just an empty string
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var configManager = WorkflowModule.GetManager<ConfigurationManager>();
});
```
  
## How to get groups
```cs
// GetAllGroups returns a list of Workflow Manager groups
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var configManager = WorkflowModule.GetManager<ConfigurationManager>();
    var allGroups = configManager.GetAllGroups();
}
```
  
## How to get users
```cs
// GetAllUsers returns a list of Workflow Manager users
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var configManager = WorkflowModule.GetManager<ConfigurationManager>();
    var allUsers = configManager.GetAllUsers();
}
```
  
## How to get job types
```cs
// GetVisibleJobTypes returns a list of job types
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var configManager = WorkflowModule.GetManager<ConfigurationManager>();
    var jobTypes = configManager.GetVisibleJobTypes();
}
```
  
## How to create a job
```cs
// CreateJob returns an ID of a new job
// it is a passed a valid job type ID as an integer
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var jobID = jobManager.CreateJob(jobTypeID);
}
```
  
## How to get a job
```cs
// GetJob returns an existing job
// it is passed a valid job ID as an integer
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var job = jobManager.GetJob(jobID);
}
```
  
## How to close a job
```cs
// CloseJobs returns a list of closed job IDs
// it is passed a list of job IDs to close
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var jobIDs = jobManager.CloseJobs(jobsToClose);
}
```
  
## How to access job info and change it
```cs
// You can change many of the exposed properties of a job and then save them
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var job = jobManager.GetJob(jobID);
    job.Description = "This is a test";
    job.Save();
}
```
  
## How to Execute a step on a job
```cs
// Gets the current step
// checks to see if it can execute it
// proceeds to do so if it can
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var job = jobManager.GetJob(jobID);
    int stepID = job.GetCurrentSteps().First();
    if(job.CanExecuteStep(stepID))
        job.ExecuteStep(stepID);
}
```
  
## How to execute a Query
```cs
// ExecuteQuery returns a query result
// Its passed either an ID or a name
ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run(() =>
{
    var jobManager = WorkflowModule.GetManager<JobsManager>();
    var queryResultReturn = jobManager.ExecuteQuery("All Jobs");
}
```
  


<!-- Manually modify page only after this tag -->
