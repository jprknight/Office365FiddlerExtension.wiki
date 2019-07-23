The Office 365 Fiddler Extension calls out to the internet each time you start Fiddler to check for application and rule set updates and to call into the Azure telemetry service so we have statistics on the extension usage.

What if you are working in an environment where you need to disable this? How do you stop it from happening?

Ideally we hope you continue to let the extension check for any available updates to notify you about them and to call into the telemetry service. However, if for example you work in a government environment where you need to turn off these types of things this is how to do it.

## Extension Application Preference

In order to stop the web calls that the Office 365 Fiddler Extension makes you will need to create a Fiddler application preference.

To create the Fiddler application preference:

Find the QuickExec bar, the black bar at the bottom of the Fiddler application.
In the bar type about:config
You will now see the list of Fiddler application preferences.
Create the following application preference (click in the very bottom row to do this) and give it a value of True

In the Quick Exec bar run:

<pre>prefs set "extensions.O365FiddlerExtension.NeverWebCall" true</pre>

## Considerations with disabling

Now that you have disabled the Office 365 Fiddler Extension from performing web calls you need to be aware of the following:

You are now no longer going to receive any update notifications as the extension is updated.
You will need to periodically check for updates yourself at https://aka.ms/O365FiddlerExtension.

The extension is now going to tell you the NeverWebCall mode is running each time you start Fiddler with the extension enabled.

## Fiddler Application Updates

While we are here you can also set this preference to stop Fiddler itself from doing update checks.

Tools > Fiddler Options  > General Tab > Uncheck "Check for updates on startup"

In the Quick Exec bar run:

<pre>prefs set "fiddler.updater.CheckFreshness" false</pre>

Next create/edit the following registry string values:

\HKEY_CURRENT_USER\Software\Microsoft\Fiddler2\

CheckForUpdates set to _False_

SendTelemetry set to _False_

SendTelemetry is not required to stop updates, but you probably don't want to send out any data so it is included here.

HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Fiddler2\

BlockUpdateCheck set to _True_

This last key seemed to actually block the update check as the first session as Fiddler attaches as the system proxy. In our lab environment we needed to create the Fiddler2 key within the Microsoft key as it was not present.