# What does the extension do?

The Extension is an Office 365 centric troubleshooting tool. A publicly available tool which brings Microsoft support knowledge of previously seen issues and solution guidance to customers whether they are in contact with Microsoft support or not.

## Features

* Sessions are coloured according to their relevance to a known condition or failure.
  * Think traffic light colours with some additions.
  * See <a href="https://github.com/jprknight/EXOFiddlerExtension/wiki/Extension-Colour-Code-Explanation">https://github.com/jprknight/EXOFiddlerExtension/wiki/Extension-Colour-Code-Explanation</a> for more details.
* Additional columns added to UI.
  * Elapsed time -- The time a request/response pair took to complete in an individual session.
  * Response server -- The type of web server which responded to the request.
  * Session Type -- This is a field populated from logic checks based on request and response values. This will contain the client used, type of connection, or process if not related to Exchange or Outlook.
  * Host IP -- The IP address of the device or server which responded to the application request.
  * Authentication -- Type of authentication involved in the session.
* Inspector tab added to the UI.
  * The extension adds an Exchange Online tab to the response inspector list.
  * This tab brings together useful information for troubleshooting issues.
  * Expect to see information from the sessions along with logic based comments in the response comments box.
* Application Logging.
  * Logs the logic checks the extension finds on sessions into the Fiddler application log for viewing.
  * Check the log tab in the Fiddler application to see the log entries generated.
* Update Checking.
  * If you load a SAZ file or click Check for Update on the extension menu the extension checks for an available update.
  * If you are live tracing (you open Fiddler to capture data, rather than double click a SAZ file) the extension does not attempt to check for update.
* Menu added to the UI to control the extension.
  * Extension Enabled -- Running the extension with all options turned on involves a performance cost. You can turn off the extension if not currently using it. This will stop all session logic processing. The inspector tab will still show, however clearly displays the extension is disabled.
  * Response Time Column Enabled (Load SAZ only), Response Server Column Enabled, and Exchange Type Column Enabled -- Each turn on or off these columns.
  * Application Logging Enabled -- Enable/disable switch for the application logging.
  * Extension Wiki -- Link out to the project Wiki.
  * Report Issues -- Link out to the project issues page.
  * Check for updates -- Extension checks against updates.
Note: Set the options you want on the menu and restart Fiddler to see the changes.