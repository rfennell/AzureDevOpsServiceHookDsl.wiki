# Development

## Project in the Solution
The solution was orginally built in Visual Studio 2015 against .NET 4.6.1. However, there is reason the .NET version cannot be changed to an older versions, it has been tested with 4.5.1. This is possible as the code does not make us of any new features of .NET 4.6.x

The solution contains the following

### TFSEventsProcessor
A MVC WebAPI project has been created which is configured to be deployed as a MSDeploy package. 

This project contains the code to load the DSL assembly dynamically at runtime using MEF

### TFSEventsProcessor.DSL & Sample.DSL
A pair of class libraries, one that holds the actual TFS DSL definitions, the other is a sample DSL used to test loading multiple libraries. These two assemblies are basically wrappers for methods within the WEBAPI project. 

In the case of the TFS DSL all the actual TFS API calls are within the WINAPI service project.

### ARMTemplate
An Azure Resource Management Template that build an Azure Web App suitable to run the WebAPI. This is consumed usually as part of a Release Pipeline

### TFSEventsProcessor.test

All the unit tests are in their own project. They use nUnit, this was historically used over MSTest because MSTest changes the location from which it tries to load external files (such as scripts) depending if it is running in VS or a build sever,  nUnit does not suffer this problem. 

**Note:** I am not sure this is still an issue with MSTest2 and the newer VSTS build systems. But it is not worth the effort to change.

MOQ is used to provide a mocking function for C# interfaces

## Libraries and APIs used

### TFS API
The project builds against the [TFS/VSTS REST API](https://www.visualstudio.com/en-us/docs/integrate/api/overview). There is no requirement for the TFS C# client DLLs to be present on the machine running the WebAPI, this is a change from the older TFSALertDSL project.

### IronPython
[IronPython](http://ironpython.net/) is used to provide the scripting engine that underpins the framework.

### Newtonsoft Json.NET
Newtonsoft Json.NET is used to provide all the JSON data handling. It's JObjects are now passed to the underlying Python Scripts.
 

All assembly references are handled via Nuget

## And any strange things you might not notice at first....
The unit test project copies the test DSL assemblies to a sub folder as a post build step. This means that the MEF loader only has to try to load valid DSL assemblies if it is pointed at this folder, as opposed to scanning the whole contents of the bin folder.

Moving the DSL assemblies to their own folder was much easier, and already a supported feature. The alternative would be to create a safe loader helper, some like [this answer on stackOverflow](http://stackoverflow.com/questions/4144683/handle-reflectiontypeloadexception-during-mef-composition).
