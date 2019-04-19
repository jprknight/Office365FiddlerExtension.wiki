This page contains detailed information / descriptions of the controls on the inspector tab.

Needs update!!!

**HTTP Status Code** -- Link to https://en.wikipedia.org/wiki/List_of_HTTP_status_codes for easy access to the response code you are looking at.

**HTTP Status Code Description** -- To the right of the response code box this box displays the standard response code description.

**Client Begin Request** -- The time the client sent the request to Fiddler.

**Client Done Response** -- The time the response to the client is completed.

**Elapsed Time** -- Client Done Response minus Client Begin Request in rounded milliseconds.

**Data Age** -- Information on how old the session data is. Presuming you have loaded a SAZ file, how old and relevant is it?

**Local Process** -- The local process of the session, keep an eye on this as you want to make sure the traffic you are looking at is for Outlook if you are troubleshooting Outlook. It is not uncommon to have other web applications traffic captured from a client machine with other apps unintentionally running.

**Response Server** -- The type of server which responded. Typically Exchange servers are going to be Microsoft-IIS/x.x - so Windows IIS servers. If you are seeing other things such as the brand of a web proxy or apache (Linux) for examples then maybe this explains the behaviour you are troubleshooting.

**Response Alert** -- Free form field which is written to from analysing the response headers / code / body.

**Response comments** -- Free form field which is written to from analysing the response headers / code / body.
