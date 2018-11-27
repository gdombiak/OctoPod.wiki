## Using Siri shortcuts with OctoPod

### What kind of things can I do via Siri?

* Warm up/Cool down multiple printers' bed
* Warm up/Cool down multiple printers' extruders
* Pause/Resume/Cancel/Restart running print job
* Get remaining print time

### How does it work?

Siri is very powerful but not yet as mature as Alexa so bear with me. OctoPod will generate Siri suggestions for the things listed above. You will have to open the *Settings app*, go to *Siri & Search* where you will find suggested Shortcuts made by OctoPod. Find the ones coming from OctoPod and for each one you will have to click on the shortcut to **record your phrase**. You will then be able to say things like "Hey Siri, cool down bed" or whatever you decided to use as your phrase. At any moment you can go back and change the phrase that better fits your needs.

If you have multiple printers, then I would recommend adding printer name to your phrase.

### Does it work with in any iOS version?

This feature relies on iOS 12 or newer. If you have an older iOS version then you will need to update your iOS if you want to make use of this feature.

### I just installed the app for the first time, how do I use this?

If you installed OctoPod for the first time (release 2.1 or newer) then as you add new printers to OctoPod, new Siri suggestions get automatically created. As explained above, you will need to go to the *Settings app* to record the phrase to use for each action.

Note that suggestions for setting bed and extruders temperatures are not created automatically. This is because OctoPod does not know the temperatures that you usually use. Once you set the temperature from the app from the Panel window then a Siri suggestion will be created for you.

### App installed was older than 2.1 and I just updated, how do I use this?

Siri suggestions will not be present by default for existing printers. The easiest way to get Siri suggestions is to go to Printers and for each printer make a change (add a space and then remove it) and save the printer. This will generate _cool down bed and extruder_, _Pause/Resume/Cancel/Restart job_ and _Get remaining print time_ suggestions. The other suggestions will be created as you use the app as mentioned above. For instance, if you set the bed temperature to 60 then a Siri suggestion for that action will be created. As mentioned above, you will need to go to the *Settings app* to record the phrase to use for each action.

### Siri action does not work anymore after changing Printer configuration

If you changed the hostname, API Key, username or password then you will need to open the *Settings app*, where you recorded the phrase for the shortcut, and delete all shortcuts for the modified printer. Just like you did the very fist time, you will need to look for existing Siri suggestions in the *Settings app* to find the ones from OctoPod and record a phrase for each action that you just deleted. 

The reason for all this trouble is that the printer information is stored in the shortcut so once you modified the printer information then that information became stale. 
