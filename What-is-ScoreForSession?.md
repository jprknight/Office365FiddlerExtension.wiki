The ScoreForSession is an internal to Fiddler function which Inspectors can call to assert how confident they are they can handle and present the best possible interpretation of the data in the session response.

For the purposes of the Office 365 Fiddler Extension this is useful when the user double clicks a session or presses return with a session highlighted. This action brings up the Inspectors tab and selects the most confident inspector.

Leave the value on the about screen as 100 to let the Office 365 Inspector assert it can handle as many session types as possible, with the chance the inspector can override more capable inspectors such as Json or XML etc.

Otherwise lower the value to anything from the 50 - 70 range, or to 0 if you prefer.

I believe most people will benefit from this being set to 100, as they double click sessions the Office 365 inspector should be the inspector which is brought straight up to provide in-depth session analysis. 

Other inspectors Raw, Json, XML can always be selected as needed. This function only impacts the initially selected inspector on the double click or return action.