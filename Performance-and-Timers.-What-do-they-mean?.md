You are investigating an Exchange Online related performance issue. What can you tell from the timers shown on the Exchange Online Inspector Tab?

The first thing you need to know is in the round trip from Outlook and Exchange Online and back again, in a Fiddler trace we don't have any data showing how long it took for the data to leave Outlook and arrive to the Fiddler proxy as in the first leg of the journey. This can be an important point if any filter drivers are present on the client computer which could effect the traffic Outlook sends/receives. -- On this last point think Enterprise level security products, which manipulate network traffic before it even leaves an end users computer.

With that said the first important piece of data we have is **Elapsed Time**, which is the time from when the request first arrives at the Fiddler proxy to the time it took to feed the data back to Outlook. The whole round trip between client and server.

Next up is **Server Think Time**, this is the important one. This number here is how long the responsible server took to process the request. If you think an Exchange Online server is giving slow responses for a given request this is where it is at.

Most telling is **Server Done Response**, this is the time it took to get the server response back to Outlook. If you see a large number here then in all likelihood the issue is more in the network than it is with the Exchange server. Remember we don't know how long it took Outlook to get the request to the Fiddler proxy (1st leg mentioned above), but we do know how long it took for the response to get pushed back to Outlook.

What do I mean by large numbers? Well this is probably different on different networks and at different times. Ideally get a working trace to compare.
