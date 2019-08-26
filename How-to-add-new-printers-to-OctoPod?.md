Most of the times this is a straight forward operation but sometimes we might run into some strange networking issues.

## Manual setup

1. Open OctoPod, go to Settings -> Printers and click on the + at the top right
1. Complete Printer Name with whatever you want to call the printer
1. Hostname is the URL address that you put in your browser to access OctoPrint
    1. If you use a Reverse Proxy then be extra sure to include _proxy_http_version 1.1_ or the web socket connection will fail. See [examples](https://discourse.octoprint.org/t/reverse-proxy-configuration-examples/1107)
    1. If you use HTTPS then make sure that the certificate is valid and you are not using default certificate of OctoPrint (more on this later)
1. Enter or scan API Key from OctoPod. Go to OctoPrint -> Settings -> API and scan QR code or copy API Key
1. Click save

If you are using a reverse proxy or some other software that will prompt for authentication (not the authentication requested by OctoPrint) then you will need to complete the HTTP Authentication section

## Assisted setup

OctoPod 2.7 or later is able to scan for existing OctoPrint instances in your local network. 

1. Open OctoPod, go to Settings -> Printers and click on the + at the top right
1. Click on _Scan_ button. It will open up a new window that shows detected OctoPrint instances
1. Select the one you want to add to OctoPod
1. Enter or scan API Key from OctoPod. Go to OctoPrint -> Settings -> API and scan QR code or copy API Key
1. Click save

Detected OctoPrint instance will work while in your local network since it's using a local IP address. If you want to access it remotely then see below.

## Can I access OctoPrint from outside of my home network?

Read the Advanced Access section of [OctoPrint's guide](https://octoprint.org/blog/2018/09/03/safe-remote-access/). To learn how to setup VPN access read [our guide](https://github.com/gdombiak/OctoPod/wiki/Using-OpenVPN-for-Remote-Access).

## How can I add my [Canvas Hub](https://www.mosaicmfg.com/blogs/news/introducing-canvas-hub) as a printer?

OctoPod 2.7 or later is able to scan for existing OctoPrint instances in your local network. Use the scan feature to find your [Canvas Hub](https://www.mosaicmfg.com/blogs/news/introducing-canvas-hub). You will need to open a browser on the URL that was found so you can copy the API key.

## Panel window does not show Print Time or Print Time Left

This means that the websocket connection to OctoPrint is failing. After some time, you will see a "Not Refreshing" message at the bottom of the Panel window. You can click on the "Not Refreshing" message to learn more about the cause of this problem.

There are usually 2 reasons for this problem. One is that you are using HTTPS and still using OctoPrint's default certificate. If this is your case, then you can change the hostname to use HTTP instead of HTTPS or you can go to Settings -> Security and disable Certificate validation. The other common reason for this problem is that your reverse proxy does not include the _proxy_http_version 1.1_ header.