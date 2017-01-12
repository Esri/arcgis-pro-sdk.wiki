The ArcGIS.Desktop.DataReviewer namespace provides access to the classes and members that offer the ability to manage Reviewer results, sessions, and batch job items.

* ArcGIS.Desktop.DataReviewer.dll

```
Language:      C# and Visual Basic
Subject:       Content
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          12/30/2016
ArcGIS Pro:    1.4
Visual Studio: 2013, 2015
```
<!-- This title is REQUIRED - DO NOT CHANGE -->
#### In this topic 

 * [Batch job items](#batch-job-items)
 * [Result items](#result-items)
 * [Session items](#session-items)

## Batch job items
A project can contain multiple batch job items with each item defining a collection of configured Data Reviewer checks. Data Reviewer checks automate the validation of a specific condition&mdash;based on its configuration&mdash;against one or more features. Checks validate different aspects of a feature’s quality that can include feature integrity, attribution, spatial relationships and metadata. Checks can be used to identify features that are non-compliant with industry best practices or data quality requirements.

You can add batch job items to a project using the `Project.Current.AddAsync` method:

```c#
//Specify the path of the Reviewer Batch Job
string batchJobPath = @"C:\Data\Attribute Validation.rbj"

//Create the item
Item reviewerBatchJobItem = null;
await QueuedTask.Run(() =>
{
	reviewerBatchJobItem = DataReviewerModule.CreateBatchJobItem(batchJobPath);
});

//Add the item to the current project
if (null != reviewerBatchJobItem && Project.Current.CanAdd(reviewerBatchJobItem))
	await Project.Current.AddAsync(reviewerBatchJobItem);
```
## Result items
A project can contain a single result item that defines a connection to a geodatabase containing a Reviewer dataset. The Reviewer dataset stores information related to sessions and their associated results. Sessions define a series of validation and quality control transactions performed by automated validation or manual inspection.

You can add result items to a project using the `Project.Current.AddAsync` method:

```c#
//Specify the path of the workspace that contains Reviewer dataset
string strReviewerResultsWorkspacePath = @"C:\Data\ReviewerWorkspace.gdb"

//Create the item
Item reviewerResultItem = null;
await QueuedTask.Run(() =>
{
	//Check if the Reviewer workspace contains current Reviewer dataset.
	if (DataReviewerModule.HasValidReviewerDataset(strReviewerResultsWorkspacePath))
	{
		reviewerResultItem = DataReviewerModule.CreateResultsItem(strReviewerResultsWorkspacePath);
	}
	else
	{
		System.Windows.MessageBox.Show("The geodatabase specified does not contain a current Reviewer dataset.", "Error", System.Windows.MessageBoxButton.OK, System.Windows.MessageBoxImage.Error);
	}
});

//Add the item to the current project
if (null != reviewerResultItem && Project.Current.CanAdd(reviewerResultItem))
	await Project.Current.AddAsync(reviewerResultItem);

```

## Session items
A project can contain multiple session items with each item defining a collection of Reviewer results. A result represents a geodatabase feature or row that has been marked as an anomaly by automated validation or manual inspection. It contains information about what that anomaly is and may include a geometry. Results are organized into Reviewer sessions and stored in a geodatabase.

You can add result items to a project using the `ReviewerResultsProjectItem.AddSessionItemAsync` method:

```c#
//Get Reviewer Results project item (ReviewerResultsProjectItem)
//A project can contain only one Reviewer Results project item
IEnumerable<ProjectItem> projectItems = Project.Current.GetItems<ReviewerResultsProjectItem>();
ReviewerResultsProjectItem resultsProjectItem = null;
if (projectItems.Count() > 0)
	resultsProjectItem = projectItems.FirstOrDefault() as ReviewerResultsProjectItem;
else
{
	System.Windows.MessageBox.Show(string.Format("Current project does not have a connection to the Reviewer Results.{0}Please add a connection to the Reviewer Results", Environment.NewLine), "Warning", System.Windows.MessageBoxButton.OK, System.Windows.MessageBoxImage.Warning);
	return;
}

if (null != resultsProjectItem)
{
	//Get the Reviewer Dataset associated with the Reviewer Results project item
	ReviewerDataset reviewerDataset = resultsProjectItem.ReviewerDataset;
	if (null != reviewerDataset)
	{
		IEnumerable<Session> reviewerSessions = null;
		await QueuedTask.Run(() =>
		{
			//Get all Reviewer sessions that are in the Reviewer dataset
			reviewerSessions = reviewerDataset.GetSessions();
			foreach (Session session in reviewerSessions)
			{
				//Add each Reviewer session to the current project
				Item sessionItem = resultsProjectItem.CreateSessionItem(session);
				resultsProjectItem.AddSessionItemAsync(sessionItem);
			}
		});
	}
}
```