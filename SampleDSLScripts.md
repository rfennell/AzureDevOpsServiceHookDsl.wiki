The web service is configured to run a script (via the web.config) when the service end point is called. The path to this script file path is define as for the email template .

The script is written in IronPython if the general form

```
import sys
# Expect at least 2 args the event type and a value unique ID
LogInfoMessage( "The following arguments were passed" )
LogInfoMessage( sys.argv )
if sys.argv[0] == "build.complete" :
   LogInfoMessage ("A build event " + sys.argv[1])
   # a sample for using the DSL to create a work item is
   #fields = {"Title": "The Title","Effort": 2, "Description": "The desc of the bug"}
   #teamproject = "Scrum (TFVC)"
   #wi = CreateWorkItem(teamproject ,"bug",fields)
   #LogInfoMessage ("Work item '" + str(wi.id) + "' has been created '" + str(wi.fields["System.Title"]) +"'")
elif sys.argv[0] == "git.push" : 
    print ("A JSON git.push event " + sys.argv[1])
elif sys.argv[0] == "tfvc.checkin" : 
    print ("A JSON tfvc.checkin event " + sys.argv[1])
else:
    print ("Was not expecting to get here")
    print sys.argv
```

## Examples

The best documentation for the script usage can be found the unit test project. Some usable ‘production’ scripts are shown below

Note: The WIKI layout may alter the indenting in these samples due to line wrapping, so use some common sense

### sendtemplatedemail.py

This sends a template based HTML format email that can include any work item fields

```
import sys
# Expect 2 args the event type and a WI id
if sys.argv[0] == "WorkItemEvent" or sys.argv[0] == "workitem.updated": 
    wi = int(sys.argv[1])
    dumpAllWorkItemFields = True
    dumpAllAlertFields = True
    showMissingFieldNames = True
    SendEmail(wi, CurrentScriptFolder() + "\EmailTemplate.htm", dumpAllWorkItemFields, dumpAllAlertFields, showMissingFieldNames)
    LogInfoMessage("Sending email for work item " + str(wi))
else:
	LogErrorMessage("Was not expecting to get here, don't know about " + sys.argv[0])
	LogErrorMessage(sys.argv)
```
The service can sends emails using a set of string parameters, e.g. subject, body etc. However, it can also send emails based on an HTML template.

The two main areas are the ‘subject’ and ‘body’ tags which correspond to the parts of the email.  You can also use the basic HTML styling accepted in HTML based emails e.g. bold, underling etc.

Any work item fields between @@markers@@ will replaced with the actual values from the TFS work item, any fields between ##markers##  will be replaced by the values from the alert event XML block. You can also append a list of all the field values using the dump field flags
```
<!-- Use the @@tag@@ for current work item field and the ##tag## for new values from the alert message --> 
<subject>The Work Item [@@System.Id@@] has been edited by [##System.ChangedBy##] </subject>
<body>
The title is '@@System.Title@@' for the work item [@@System.Id@@] &lt;br /&gt;
The current value of my custom WI field is '@@Bm.CustomField1@@' and this field should give an error '@@Incorrect.Field@@' &lt;br /&gt;
You can also access the changes from the alert, these only work if the named field has changed for a given alert. So this might ##Microsoft.VSTS.Scheduling.StoryPoints## work but ##Made.Up## will not
</body>
<wifieldheader>&lt;br /&gt;&lt;br /&gt;&lt;strong&gt;&lt;u&gt;All fields present in the work item&lt;/strong&gt;&lt;/u&gt;&lt;br /&gt;</wifieldheader>
<alertfieldheader>&lt;br /&gt;&lt;br /&gt;&lt;strong&gt;&lt;u&gt;All changed fields in the alert&lt;/strong&gt;&lt;/u&gt;&lt;br /&gt;</alertfieldheader>

```

### changeparentworkitemstate.py

Performs a roll up state change on a parent work item, setting it to done when all the child work items are done

```
import sys
# Expect 2 args the event type and a value unique ID for the wi
if sys.argv[0] == "workitem.updated" : 
    wi = GetWorkItem(int(sys.argv[1]))
    parentwi = GetParentWorkItem(wi)
    if parentwi == None:
        LogInfoMessage("Work item '" + str(wi.id) + "' has no parent")
    else:
        LogInfoMessage("Work item '" + str(wi.id) + "' has parent '" + str(parentwi.id) + "'")

        results = [c for c in GetChildWorkItems(parentwi) if c["fields"]["System.State"] != "Done"]
        if  len(results) == 0 :
            LogInfoMessage("All child work items are 'Done'")
            parentwi["fields"]["System.State"] = "Done"
            UpdateWorkItem(parentwi)
            msg = "Work item '" + str(parentwi.id) + "' has been set as 'Done' as all its child work items are done"
            SendEmail("richard@blackmarble.co.uk","Work item '" + str(parentwi.id) + "' has been updated", msg)
            LogInfoMessage(msg)
        else:
            LogInfoMessage("Not all child work items are 'Done'")
else:
	LogErrorMessage("Was not expecting to get here")
	LogErrorMessage(sys.argv)

```

### incrementbuildversion.py

Updates the minor version number when a built is set to the released state

```
import sys
# Expect 2 args the event type and a value unique ID for the build
if sys.argv[0] == "build.complete" : 
	build = GetBuildDetails(int(sys.argv[1]))
	if str(build["result"]) == "succeeded" : 
		majorVersion = GetBuildArgument(str(build["definition"]["url"]),"MajorVersion")
		newMinorVersion = IncrementBuildArgument(str(build["definition"]["url"]),"MinorVersion")
		msg = "'" + str(build["definition"]["name"]) + "' version incremented to " + majorVersion + "." + str(newMinorVersion) +".x.x"
		SendEmail("richard@blackmarble.co.uk",str(build["definition"]["name"]) + " version incremented", msg)
		LogInfoMessage(msg)
else:
	LogErrorMessage("Was not expecting to get here")
	LogErrorMessage(sys.argv)

```

### setbuildtag.py

Get the tags on a build
```
import sys
# Expect 2 args the event type and a value unique ID for the build
if sys.argv[0] == "build.complete" : 
    build = GetBuildDetails(int(sys.argv[1]))
    # Not that sensible a demo as the tag is probably not there 
    if str(build["result"]) == "succeeded" : 
        AddBuildTag(str(build["url"]), "Good Build")
        msg = "'" + str(build["buildNumber"]) + "' tag set'"
    else:
        RemoveBuildTag(str(build["url"]), "Good Build")
        msg = "'" + str(build["buildNumber"]) + "' tag removed'"
    SendEmail("richard@blackmarble.co.uk", str(build["buildNumber"]) + "tag changed " , msg)
    LogInfoMessage(msg)
else:
    LogErrorMessage("Was not expecting to get here")
    LogErrorMessage(sys.argv)
```

### getchangeset.py

Gets a change test

```
import sys
# Expect 2 args the event type and a value unique ID
if sys.argv[0] == "tfvc.checkin" : 
    print ("A JSON tfvc.checkin event " + sys.argv[1])
    cs = GetChangesetDetails(int(sys.argv[1]))
    msg = "Changeset '" + str(cs["changesetId"]) + "' has the comment '" + str(cs["comment"]) +"' and contains " + str(len(cs["changes"])) + " files"
    SendEmail("richard@blackmarble.co.uk", "Changeset '" + str(cs["changesetId"])  , msg)
    LogInfoMessage(msg)
else:
	LogErrorMessage("Was not expecting to get here")
	LogErrorMessage(sys.argv)
	
```

### getcommitsinpull.py

Gets all the commits in a push to a Git Repo

```
import sys
# Expect 3 args the event type and a value unique ID
if sys.argv[0] == "git.push" : 
    print ("A JSON git.push event for repo " + sys.argv[1] + " and ID " +  sys.argv[2])
    p = GetPushDetails(sys.argv[1], int(sys.argv[2]))
    msg = "Pull '" + str(p["pushId"]) + "' contains " + str(len(p["commits"])) + " commit(s)"
    for c in p["commits"] :
        msg += "<li>  Commit:" + str(c["commitId"])
    SendEmail("richard@blackmarble.co.uk", "Push: " + str(p["pushId"]) , msg)
    LogInfoMessage(msg)
else:
	LogErrorMessage("Was not expecting to get here")
	LogErrorMessage(sys.argv)

```

### markparentsasblockedifchildblocked.py

Marks a parent work item with a blocked TAG if an task work item is blocked.
```
import sys
# Expect 2 args the event type and a value unique ID for the wi
if sys.argv[0] == "workitem.updated" : 
    wi = GetWorkItem(int(sys.argv[1]))
    parentwi = GetParentWorkItem(wi)
    if parentwi == None:
        LogInfoMessage("Work item '" + str(wi.id) + "' has no parent")
    else:
        LogInfoMessage("Work item '" + str(wi.id) + "' has parent '" + str(parentwi.id) + "'")

        # check in case there is no tag set
        tags = ""
        if parentwi["fields"]["System.Tags"] is not None :
            tags = str(parentwi["fields"]["System.Tags"])
        LogInfoMessage("Current tags set '" + tags + "'") 

        results = [c for c in GetChildWorkItems(parentwi) if c["fields"]["Microsoft.VSTS.CMMI.Blocked"] == "Yes"]
        if  len(results) == 0 :
            LogInfoMessage("No child work items are 'BLOCKED'")
            parentwi["fields"]["System.Tags"] = tags.replace("BLOCKED","")
            UpdateWorkItem(parentwi)
            msg = "Work item '" + str(parentwi.id) + "' has been had 'BLOCKED' tag removed as no child work items are BLOCKED"
            LogInfoMessage(msg)
        else:
            LogInfoMessage("Some child work items are 'BLOCKED'")
            parentwi["fields"]["System.Tags"] = tags + ", BLOCKED"
            UpdateWorkItem(parentwi)
            msg = "Work item '" + str(parentwi.id) + "' has had 'BLOCKED' tag added as one or more child work item is BLOCKED"
            LogInfoMessage(msg)
else:
	LogErrorMessage("Was not expecting to get here")
	LogErrorMessage(sys.argv)

```
