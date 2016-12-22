### DSL Library Methods

The full list of DSL methods can be found by inspecting the DSL library project.

[MEF](https://msdn.microsoft.com/en-us/library/dd460648(v=vs.110).aspx) is used to load the DslLibrary assembly at runtime. This library can be extended or replaced, the only requirement for DSL Library is that it implements the IDslLibray interface. This requires four properties are set

- TfsProvider  - Instance of TFS provider
- EmailProvider - Instance of the Email provider
- EventDataProvider - The raw event JSON processor
- ScriptFolder - ScriptFolder

The TFS DSL, at time of writing, provides the following methods, check the code base for the current list in the project [tfseventsprocessor.dsl](https://github.com/rfennell/VSTSServiceHookDsl/blob/master/TFSEventsProcessor.Dsl/DslLibrary.cs)

Trigger events that have sample scripts that show how to more data related to the trigger 
- AddBuildTag - Sets a tag on a build
- CreateWorkItem - Create a new work item
- GetBuildArgument - Get a build argument value 
- GetBuildDetails - Gets the details of a build from TFS
- GetBuildTags - Gets the tags on a build from TFS
- GetChangesetDetails - Gets a changeset from TFS
- GetChildWorkItems - Gets the child work items from TFS for a workitem object 
- GetCommitDetails - Gets the details of Git changeset
- GetParentWorkItem - Gets the parent work item from TFS for a workitem object 
- GetPushDetails - Gets the details of Git push
- GetWorkItem - Gets a work item from TFS from its Id
- IncrementBuildArgument - Update a number build arguments to new values e.g. 
- LogDebugMessage - Sends a message to the debug level logger managed by nLog
- LogErrorMessage - Sends a message to the error level logger managed by nLog
- LogInfoMessage - Sends a message to the info level logger managed by nLog
scripts
- SetBuildArgument - Sets a build argument value
- SendEmail -  Send an email. This method appears in two forms, one that takes a set of string. The second uses a template file (see template format)
1 to 2
- SetBuildRetension - Sets the build retention
- UpdateWorkItem - Saves a work item back to TFS

All other trigger events are handled, but there are no sample scripts, or method to more data related to the trigger,