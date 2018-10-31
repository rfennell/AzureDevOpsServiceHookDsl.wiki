## Tested Platforms

As the processing is handled by a .NET MVC web site called via a HTTP REST call then it should work with any version of Azure DevOps that can make a Service Hook call. 

The majority of the development has been done against Azure DevOps Services (VSTS).

The system has also been tested against Azure DevOps Service (TFS), but not as extensively 

## Distribution Media

The service is usually built as a MSDeploy package and stored as a [release](https://github.com/rfennell/AzureDevOpsServiceHookDsl/releases). This can be installed in a variety of ways i.e. part of a release pipeline, IIS Manager or via a .CMD from the command line.

The service can also be built as a file system package, but you will need to do that yourself in Visual Studio 

This documentation assumes installation into an Azure Web App, but it can be installed on a dedicated web site on your TFS server using the IIS Manager UI. You can however place the DSL WEBAPI endpoint on any IIS server or Azure WebApp instance your Azure DevOps Services/Server can see. 

Note that if placing the DSL endpoint on the same server as the TFS AT you need to consider [Windows Loopback protection](https://support.microsoft.com/en-gb/kb/896861)

Note that you can setup this service to make use of SSL or an web existing site, this will require some additional setup steps, details of these can be found on Microsoft IIS documentation sites.

## Installation

This example assumes you are installing the WebAPI onto Azure, but it can be used on a private IIS instance maybe running on an Azure IaaS VM too, but I assume you will know how to do this if it is something you need.

### Setup the Web App

1. Open the Azure Portal https://portal.azure.com 
2. Create an new Web application, it can be on the "Free" resource plan, it needs nothing special
3. Get the MSDeploy package from the [releases page](https://github.com/rfennell/AzureDevOpsServiceHookDsl/releases) and un-zip it. 
4. In the **AzureDevOpsEventsProcessor_MsDeploy** folder edit the **AzureDevEventsProcessor.SetParameters.xml** file with your web.config settings, replace the __XXX__ markers with your values. If you look at the **web.config** sample at the end if this section to enter you side it will provide sensible values.

```
<?xml version="1.0" encoding="utf-8"?>
<parameters>
  <setParameter name="IIS Web Application Name" value="__SiteName__" />
  <setParameter name="EmailDomain" value="__EMAILDOMAIN__" />
  <setParameter name="LogEventsToFile" value="__LOGEVENTSTOFILE__" />
  <setParameter name="LoggingFolder" value="__LOGGINGFOLDER__" />
  <setParameter name="SMTPServer" value="__SMTPSERVER__" />
  <setParameter name="SMTPPort" value="__SMTPPORT__" />
  <setParameter name="SMTPUsername" value="__SMTPUSERNAME__" />
  <setParameter name="SMTPPassword" value="__SMTPPASSWORD__" />
  <setParameter name="FromEmail" value="__FROMEMAIL__" />
  <setParameter name="ScriptFile" value="__SCRIPTFILE__" />
  <setParameter name="DSLFolder" value="__DSLFOLDER__" />
  <setParameter name="ScriptFolder" value="__SCRIPTFOLDER__" />
  <setParameter name="UseSubscriptionId" value="__USESUBSCRIPTIONID__" />
  <setParameter name="UserNameForUser" value="__USERNAME__" />
  <setParameter name="PasswordForUser" value="__PASSWORD__" />
  <setParameter name="InstanceName" value="__INSTANCENAME__" />
  <setParameter name="InstancePAT" value="__INSTANCEPAT__" />
</parameters>
```

**Note:** As an alternative you could set these values via the Azure Portal as Application Settings, this is probably a more secure option, but see below...

4. To upload to Azure you need the Publish Settings. You can find in the Azure Portal for the Web Application, select Overview blade > More menu (top right) > Download Publish profile
5. Use the **AzureDevOpsEventsProcessor.deploy.cmd** file to publish to your new Azure site, using the credentials from the Azure Portal 

```
AzureDevOpsEventsProcessor.deploy.cmd /y /m:"<PublishUrl>" -allowUntrusted /u:"<PublishUser>" /p:"<PublishPassword>" /a:Basic  
```
eg.

```
AzureDevOpsEventsProcessor.deploy.cmd  /y /m:https://mywebsite.scm.azurewebsites.net:443/msdeploy.axd -allowUntrusted /u:"$mywebsite" /p:"1234567890qwertyuiop" /a:Basic
```

6. You can check the site is up with a HTTP Get e.g. in a browser hit the url, you should get back a page with a version number and a machine name

```
http://<yoursite>.azurewebsites.net/api/webhook
```
### Other Deployment Options

_Of course, you do also have the option to build the the file system distribution and place the files in the root of the new site via FTP and ignore MSDeploy if you wish_

## Authentication

_This is probably the most complex part to get your head around_

There are two parts to the authentication

- From the Azure DevOps Service Hook to the WebApi (as username & password pair from the **web.config**)
- From the WebApi back to the Azure DevOps instance to get extra data and update things (probably as PAT _see below_)

**Both these pieces of authentication details are stored in the **web.config** file, but not in the **AppSettings** section, so cannot be overridden by the Azure Application Settings. **

**Hence it is probably best that these values are set either**

**- via the MSDeploy process detailed above**
**- manually**

### Authentication back from the Event Processor back to Azure DevOps

The event processor supports three ways to provide authentication back to the Azure DevOps Services (VSTS) or Service (TFS) instance.

Set this if you are using a global [Personal Access Tokens](https://www.visualstudio.com/en-us/docs/setup-admin/team-services/use-personal-access-tokens-to-authenticate) that will be used for all callbacks to the VSTS server that generated the trigger. This is the best method to use for both TFS 2015 onwards and VSTS. If this is not set the Web site will look for an entry on **VSTSIdentity** section where it tried to find a pair that matches this VSTS instance name to provide a PAT. If all this fails, it falls back to using the default credentials of the AppPool running the code, which might be a good solution for on-premises systems.

#### Default Credentials

(TFS only) If you don't set a **PAT** value or **VSTSInstance** value pair in the **web.config**, then the default credentials of the AppPool will be used. The AppPool service account could be granted rights on any number of TFS servers**

#### PAT
You can set a single PAT token to use for all calls to the Azure DevOps instance, this is set in the **web.config** or Azure Application Settings.
 
**It is important to remember that there is a one to one relationship between this WEBAPI site and a Azure DevOps instance if you are using a PAT token for authentication. 

#### VSTSInstance Name Value Pairs
In the **web.config** there is is VSTSInstance section, this can contain a number of name value pairs. The name can be in any of three formats. This model is recommended as it allow one WEBAPI site to support many Azure DevOps instances

```
  <VSTSInstance>
    <!--<add key="[your instance]" value="[your personal access token]" />-->
    <!--<add key="[your instance].visualstudio.com" value="[your personal access token]" />-->
    <!--<add key="dev.azure.com/[your instance]" value="[your personal access token]" />-->
  </VSTSInstance>
```

### Authentication back to the Event Processor from to Azure DevOps

The WEBAPI is secured using a username and password that are stored in the **web.config** in the **users** section

```
  <Users>
    <!--<add key="[a user]" value="[Pass@w0rd1]" />-->
  </Users>
```

## DSL Library

The MSDeloy package **DOES NOT** ship with an actual DSL library, but it is in the Release ZIP. The main reason for this is because there is a good chance you will want to create your own DSL that allow linking to your own systems. So to install a DSL you therefore have three options

- Create your own using samples provided
- Download this projects source and build the provided reference implementation
- **THE EASIST OPTION** Get the **AzureDevOpsEventsProcessor.Dsl.dll** implementation from the main release ZIP

Whichever option (or options, remember you can have multiple DSL libraries loaded at the same time) you choose place the DLL(s) in the folder specified in the web.config (see below). You will probably do this with an FTP client. Or you could use the [App Service Editor](https://www.hanselman.com/blog/AzureAppServiceSecretsAndWebSiteHiddenGems.aspx) in the Azure Portal, this is a good tool for debug too.

## Registering Web Hook

Once the webhook endpoint is up and running you can register it with Azure DevOps Server or Service (TFS/VSTS) I will call it Azure DevOps after this point, but the process is the same for TFS 2015 onwards

1. In Azure DevOps open a Team Project
2. Press the settings button/menu option and pick **Service Hooks** 
3. Press the add button
4. Pick the Web Hooks Option
5. Pick the event you wish to trigger the call to the end point. Note that at this time not all the possible triggers are supported by the samples in the DSL (but you can add any you need). The ones there are sample for are:
    - build.complete
    - workitem.created
    - workitem.updated 
    - git.push
    - tfvc.checkin
6. Provide the connection details, at a minimum you need
    - The URL e.g. http://<yoursite>.azurewebsites.net/api/webhook
    - The username (as set in the web.config) e.g. user1
    - The appropriate password (as set in the web.config)
7. You can use the test button to make sure you have these details correct, it sends a test message which can be useful to check out all your logging and setup.

### What Script to run

You have a number of options

- Specify the name of a script in **ScriptFile** setting in the **web.config**. This is run for all events
- Leave the name for the script in the **web.config** empty and the **UseSubscriptionId** set to **false** and the name of the event e.g. **workitem.created** will be used as the scriptname 
- Leave the name for the script in the **web.config** empty and the **UseSubscriptionId** set to **true** and the subscriptionID of the event, a GUID will be used as the scriptname. This is the prefered option as it allows a single WEBAPI to support many scripts, one per subscription.  

## Day to Day

Once it is all setup you can monitor what is happening on the Team Projects Service Hooks page

![Service Hook Screenshot](servicehook1.png)

## Web.Config Reference

All the service configuration is done via the web.config installed by MSDeploy in the previous steps. 

If editing the web.config you can:

- edited manually as needed using Notepad or any other text editor and ftp/copy the files to the correct location.
- edited the values as part of a release deployment pipeline

**Important** If you are using Azure you also have the option to set the [Application Settings](https://azure.microsoft.com/en-us/blog/windows-azure-web-sites-how-application-strings-and-connection-strings-work/) via the Azure Portal. This will override the setting in the web.config, but not the PAT token or Password as these are not stored in the AppSettings section

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="Users" type="System.Configuration.NameValueSectionHandler" />
    <section name="VSTSInstance" type="System.Configuration.NameValueSectionHandler" />
  </configSections>
  <!-- A list of users who can connect to the service-->
  <Users>
    <!--<add key="[a user]" value="[Pass@w0rd1]" />-->
  </Users>
  <!-- Supports three forms if Azure DevOps instance name-->
  <VSTSInstance>
    <!--<add key="[your instance]" value="[your personal access token]" />-->
    <!--<add key="[your instance].visualstudio.com" value="[your personal access token]" />-->
    <!--<add key="dev.azure.com/[your instance]" value="[your personal access token]" />-->
  </VSTSInstance>
  <appSettings>
    <!-- The domain name to append to the user names associated with work items and name not a UPN -->
    <add key="EmailDomain" value="domain.local" />
    <!-- If true incomming events are saved to the LoggingFolder -->
    <add key="LogEventsToFile" value="False" />
    <!-- The folder the incomming alerts will be dumped to if requested -->
    <add key="LoggingFolder" value="~/app_data" />
    <!-- Address of SMTP server used to send email -->
    <add key="SMTPServer" value="smtp.domain.local" />
    <!-- Address of SMTP server used to send email -->
    <add key="SMTPPort" value="25" />
    <!-- User to login to SMTP server used to send email (default creds used if blank) -->
    <add key="SMTPUsername" value="" />
    <!-- Password to login to SMTP server used to send email -->
    <add key="SMTPPassword" value="" />
    <!-- The email address that email should be sent from -->
    <add key="FromEmail" value="webhook@domain.local" />
    <!-- The script to run when event raised, if left blank the script name in for form [eventype].py will be used -->
    <!--<add key="ScriptFile" value="setbuildretensionbyquality.py"/>-->
    <add key="ScriptFile" value="basic.py" />
    <!-- The location to load DSL library from-->
    <add key="DSLFolder" value="~/dsl" />
    <!-- The location to load DSL library from-->
    <add key="ScriptFolder" value="~/scriptfolder" />
    <!-- If true use the scruption ID for script name, if false use the event type -->
    <add key="UseSubscriptionId" value="False" />
    <!-- Legacy, a global PAT to be used in place of name value pairs -->
    <add key="PAT" value="" />
  </appSettings>
  ..... all the rest of the file 
```
 

