You are investigating an Exchange Online related performance issue. What can you tell from the timers shown on the Exchange Online Inspector Tab?

The first thing you need to know is in the round trip from say Outlook and Exchange Online and back again, in a Fiddler trace we don't have any data showing how long it took for the data to leave Outlook and arrive to the Fiddler proxy as in the first leg of the journey. This can be an important point if any filter drivers are present on the client computer which could effect the traffic Outlook sends/receives.

With that said the first important piece of data we have is **elapsed time**, which is the time from when the request first arrives at the Fiddler proxy to the time it took to feed the data back to Outlook.

