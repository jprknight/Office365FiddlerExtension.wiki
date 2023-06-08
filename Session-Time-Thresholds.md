There are two session time thresholds for processing long running sessions.

Warning Session Time Threshold - Used to highlight a session which runs longer than this value, but not longer than the Slow Running Session Threshold. The default value is 2500 or 2.5 seconds.

Slow Running Session Threshold - Used to highlight a session which is considered slow. The default value is 5000 or 5 seconds.

Though these values can now be changed in the extension options of the about window (accessed from the menu), I've run into very few scenarios where session times have been useful. This is something within the extension to think of last if nothing else in the Fiddler trace you're looking at highlights anything.

If session time is an issue chances are troubleshooting should be performed with network captures.

Lastly, these are my best guess values that makes sense. You're free to change them, but 99% of people using the extension won't need to.