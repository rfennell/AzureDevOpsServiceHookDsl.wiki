# Configuration

## Distribution Media

The service usually built as a MSDeploy package. This can be installed in a variety of ways i.e. IIS Manager or command line, and into a dedicated web site or virtual application, or using a Release pipeline. The choice is yours at installation time.

The service can also be built as a file system package. Which has been built and ZIP’d into a single file for ease of distribution in the downloads area 

This documentation assumes installation into an Azure Web App, but it can be installed on a dedicated web site on your TFS server using the IIS Manager UI. You can however place the DSL endpoint on any IIS server or Azure WebApp instance your TFS/VSTS server can see. 

Note that if placing the DSL endpoint on the same server as the TFS AT you need to consider [Windows Loopback protection](https://support.microsoft.com/en-gb/kb/896861)

Note that you can setup this service to make use of SSL or an existing site, this will require some additional setup steps, details of these can be found on Microsoft IIS documentation sites.

## Installation

This example assumes you are installing the WebAPI onto Azure, but it can be used on a private IIS instance too, I assume you will know how to do this.

1. Open the Azure Portal https://portal.azure.com 
2. Create an new Web application, it can be on the "Free" resource plan, it needs nothing special
3. Get the MSDeploy package
    - Edit the setparameters.xml file with your web.config Settings (Overview blade, More menu, Download Publish profile)
    - Use the .CMD file to publish to your new Azure site, getting the credentials from the Azure Portal 

```
TFSAlertProcessor.deploy.cmd /y /m:"<PublishUrl>" -allowUntrusted /u:"<PublishUser>" /p:"<PublishPassword>" /a:Basic  
```

You do also have the option to build the the file system distribution and place the files in the root of the new new site via FTP.

## DSL Library

The main distribution media **DOES NOT** ship with an actual DSL library. This is because there is a good chance you will want to create your own.  So you therefore have three options

- Create your own using samples provided
- Download this projects source and build the provided reference implementation
- **THE EASIST OPTION** Download the **TFSEventsProcessor.Dsl.dll** implementation from the same page as the main release

Whichever option (or options, remember you can have multiple DSL libraries loaded at the same time) you choose place the DLL(s) in the folder specified in the web.config (see below)

## Web.Config (usually done once)

All the service configuration is done via the web.config installed by MSDeploy in the previous steps. 

If editing the web.config you can:

- edited manually as needed using Notepad or any other text editor and ftp/copy the files to the correct location.
- edited the values as part of a release deployment pipeline

**Important** If you are using Azure you also have the option to set the [Application Settings](https://azure.microsoft.com/en-us/blog/windows-azure-web-sites-how-application-strings-and-connection-strings-work/) via the Azure Portal. THis will override the setting in the web.config.

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="Users" type="System.Configuration.NameValueSectionHandler" />
  </configSections>
  <Users>
    <!-- Accounts that can be used to access the REST endpoint for a POST-->
    <add key="user1" value="Pass@w0rd1" />
  </Users>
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
    <!-- The PAT to use in place of default creds of IIS AppPool, default creds used if blank-->
    <add key="PAT" value="" />
    
  </appSettings>
  <!--
    For a description of web.config changes see http://go.microsoft.com/fwlink/?LinkId=235367.

    The following attributes can be set on the <httpRuntime> tag.
      <system.Web>
        <httpRuntime targetFramework="4.5" />
      </system.Web>
  -->
  <system.web>
    <compilation debug="true" targetFramework="4.6.1" />
    <pages controlRenderingCompatibilityVersion="4.0" />
  </system.web>
  
  ..... all the rest of the file 
```
 

## Registering Web Hook

