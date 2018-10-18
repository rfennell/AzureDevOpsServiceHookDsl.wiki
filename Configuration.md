## Tested Platforms

As the processing is handled by a .NET MVC web site called via a HTTP REST call then it should work with any version of TFS that can make a Service Hook call. 

The majority of the development has been done against VSTS.

The system has also been tested against TFS 2015 and 2017, but not as extensively 

## Distribution Media

The service is usually built as a MSDeploy package and stored as a [release](https://github.com/rfennell/VSTSServiceHookDsl/releases). This can be installed in a variety of ways i.e. part of a release pipeline, IIS Manager or via a .CMD from the command line.

The service can also be built as a file system package, but you will need to do that yourself in Visual Studio 

This documentation assumes installation into an Azure Web App, but it can be installed on a dedicated web site on your TFS server using the IIS Manager UI. You can however place the DSL WEBAPI endpoint on any IIS server or Azure WebApp instance your TFS/VSTS server can see. 

Note that if placing the DSL endpoint on the same server as the TFS AT you need to consider [Windows Loopback protection](https://support.microsoft.com/en-gb/kb/896861)

Note that you can setup this service to make use of SSL or an web existing site, this will require some additional setup steps, details of these can be found on Microsoft IIS documentation sites.

## Installation

This example assumes you are installing the WebAPI onto Azure, but it can be used on a private IIS instance maybe running on an Azure IaaS VM too, but I assume you will know how to do this if it is something you need.

### Setup the Web App

1. Open the Azure Portal https://portal.azure.com 
2. Create an new Web application, it can be on the "Free" resource plan, it needs nothing special
3. Get the MSDeploy package from the [releases page](https://github.com/rfennell/VSTSServiceHookDsl/releases) and un zip it. 
4. In the **TfsEventsProcessor_MsDeploy** folder edit the **TfsEventsProcessor.SetParameters.xml** file with your web.config settings, replace the __XXX__ markers with your values. If you look at the **web.config** sample at the end if this section to enter you side it will provide sensible values.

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
</parameters>
```

**Note:** As an alternative you could set these values via the Azure Portal as Application Settings, this is probably a more secure option, see below

4. To upload to Azure you need the Publish Settings. You can find in the Azure Portal for the Web Application, select Overview blade > More menu (top right) > Download Publish profile
5. Use the **TfsEventsProcessor.deploy.cmd** file to publish to your new Azure site, using the credentials from the Azure Portal 

```
TfsEventsProcessor.deploy.cmd /y /m:"<PublishUrl>" -allowUntrusted /u:"<PublishUser>" /p:"<PublishPassword>" /a:Basic  
```
eg.

```
TfsEventsProcessor.deploy.cmd  /y /m:https://mywebsite.scm.azurewebsites.net:443/msdeploy.axd -allowUntrusted /u:"$mywebsite" /p:"1234567890qwertyuiop" /a:Basic
```

6. You can check the site is up with a HTTP Get e.g. in a browser hit the url, you should get back a page with a version number and a machine name

```
http://<yoursite>.azurewebsites.net/api/webhook
```

**It is important to remember that at present there is a one to one relationship between this WEBAPI site and a TFS/VSTS instance if you are using a PAT token for authentication. This is not the case if using default credentials within a on-premise setup as the AppPool service account could be granted rights on any number of TFS servers**

The important settings to note that are not so obvious or confusing are
- **PAT**: Set this if you are using a global [Personal Access Tokens](https://www.visualstudio.com/en-us/docs/setup-admin/team-services/use-personal-access-tokens-to-authenticate) that will be used for all callbacks to the VSTS server that generated the trigger. This is the best method to use for both TFS 2015 onwards and VSTS. If this is not set the Web site will look for an entry on **VSTSIdentity** section where it tried to find a pair that matches this VSTS instance name to provide a PAT. If all this fails, it falls back to using the default credentials of the AppPool running the code, which might be a good solution for on-premises systems.
- **PASSWORD**: This is potentially another confusing one, I admit; it is the password to connect to the WEBAPI endpoint used for the POST method. The confusing bit is I default the username to be **user1**. However, you can change both the username and password if you wish by editing the appropriate section in the **web.config** file (see below) once the installation is done.

_Of course, you do also have the option to build the the file system distribution and place the files in the root of the new site via FTP and ignore MSDeploy if you wish_

### DSL Library

The MSDeloy package **DOES NOT** ship with an actual DSL library, but it is in the Release ZIP. The main reason for this is because there is a good chance you will want to create your own DSL that allow linking to your own systems. So to install a DSL you therefore have three options

- Create your own using samples provided
- Download this projects source and build the provided reference implementation
- **THE EASIST OPTION** Get the **TFSEventsProcessor.Dsl.dll** implementation from the main release ZIP

Whichever option (or options, remember you can have multiple DSL libraries loaded at the same time) you choose place the DLL(s) in the folder specified in the web.config (see below). You will probably do this with an FTP client. Or you could use the [App Service Editor](https://www.hanselman.com/blog/AzureAppServiceSecretsAndWebSiteHiddenGems.aspx) in the Azure Portal, this is a good tool for debug too.

### Registering Web Hook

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
    - The appropriate password
7. You can use the test button to make sure you have these details correct, it sends a test message which can be useful to check out all your logging and setup.

### Day to Day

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
  <Users>
    <add key="user1" value="Pass@w0rd1" />
  </Users>
  <VSTSInstance>
    <add key="[your instance].visualstudio.com" value="[your personal access token]" />
  </VSTSInstance>
  <appSettings>
    <!-- The domain name to append to the user names associated with work items and name not a UPN -->
    <add key="EmailDomain" value="domain.local" />
    <!-- If true incomming events are saved to the LoggingFolder -->
    <add key="LogEventsToFile" value="False" />
    <!-- The folder the incomming alerts will be dumped to if requested -->
    <add key="LoggingFolder" value="~/app_data/logs" />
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
    <add key="ScriptFile" value="fullscript.py" />
    <!-- The location to load DSL library from-->
    <add key="DSLFolder" value="~/dsl" />
    <!-- The location to load DSL library from-->
    <add key="ScriptFolder" value="~/scriptfolder" />
    <!-- True if the subscriptionID should be used for the script name or the event name if a default script is not set -->
    <add key="UseSubscriptionId" value="False" />
    
  </appSettings>
   ..... all the rest of the file 
```
 

