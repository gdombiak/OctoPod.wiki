We will try to answer common questions and issues here in this FAQ.

## Problems adding new printers

Read [this guide](https://github.com/gdombiak/OctoPod/wiki/How-to-add-new-printers-to-OctoPod%3F)

## How do I cancel, resume, restart or pause a print job?

When a job is running, go to the _Panel_ window and click on the blue icon with the 'i' next to the progress bar. A new window will appear with buttons that you can use to cancel, resume, restart or pause the running print job.

## How do I set the temperature of the extruder or the bed?

Go to the _Panel_ window and under _Printer Status_ you will see blue icons with an 'i'. Click on this icon to set the desired temperature.

## How do I flip OctoPrint's cameras?

Just like with many other features, OctoPod automatically reads OctoPrint's configuration and applies same settings to the app. To flip OctoPrint's camera, you have to log into OctoPrint and go to settings -> webcam. Check on the desired flip setting and once saved you will see OctoPod automatically flipping the camera.

## How do I use OctoPod with multiple cameras?

Install the [MultiCam plugin](https://plugins.octoprint.org/plugins/multicam/) in OctoPrint and configure the URL of the cameras in OctoPrint. OctoPod will be automatically updated and display the configured cameras. OctoPod can only render MJPEG so make sure that you are streaming using MJPEG.

It is not recommended to connect more than 1 camera to the RPi that runs OctoPrint since that may affect OctoPrint's operation and your print. Instead plug your other cameras to other RPis or other computers (or just use an IP camera). I like using [motionEyeOS](https://github.com/ccrisan/motioneyeos/wiki).

## How do I use PSU Control or TPLink Smartplug features?

You need to install [PSU Control plugin](https://plugins.octoprint.org/plugins/psucontrol/) or [TPLink Smartplug plugin](https://plugins.octoprint.org/plugins/tplinksmartplug/) to enable these features. Configure things in OctoPrint's admin console. OctoPod will automatically detect that the plugin is installed and read its configuration. Go to the main Panel in the app and swipe the bottom panel. You should see new panels appearing as you install these plugins. You can then turn things on and off from the app. 

For plugs to appear in the app, make sure to complete the IP and the label in the TPLink Smartplug plugin.

## How do I use Siri to control the printer?

See [Siri integtation](https://github.com/gdombiak/OctoPod/wiki/Siri-integration-with-OctoPod) to learn how to use Siri to control OctoPrint and your printer.