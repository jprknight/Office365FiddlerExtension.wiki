## Reliability of data with utilFindInResponse

While revisiting the code in the extension in May 2021 I found a function called "utilFindInResponse" was giving me inconsistent results when running a live trace. Loading the same data from a SAZ file was performing as expected.

The issue here is the utilFindInresponse function is used in a number of logic checks in the extension and without the response body being immediately available for checking, these logic checks give false negatives.

My conclusion to this issue is timing. When the logic check fires Fiddler has yet to receive the response data from the server, so any logic check for the presence of x will come up negative.

I did experiment with "do (sleep) while response body is not available" type code, but this was equally unreliable or Fiddler application performance suffered (Fiddler actually wouldn't start), so I won't be implementing a wait on the data at least for the time being. I have left notes in the code if anyone has an interest in digging into this.

My suggestion to anyone using the extension is to collect the Fiddler trace, save it as a SAZ file, then load the SAZ file back into Fiddler so the extension can perform all the logic checks on immediately available request/response pairs and provide the most accurate information available.