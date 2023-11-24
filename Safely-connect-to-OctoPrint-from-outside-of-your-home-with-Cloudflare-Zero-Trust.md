# Intro
The options you had until today to connect to OctoPrint from outside of your home were 4:
1. __Port Forward__: Open a port in your home router + port forward + reverse proxy + dynamic dns (or static one)
2. __VPN__: Setup your own VPN ([see guide](https://github.com/gdombiak/OctoPod/wiki/Using-OpenVPN-for-Remote-Access))
3. __Obico__: The former "The Spaghetti Detective" acts as a tunnel to let you connect from outside your home
4. __OctoEverywhere__: Also a tunnel that let's you connect from outside your home

We can now add yet another option called __Cloudflare Zero Trust Tunneling__. This option is as safe as using a VPN and it might be even easier to setup. Moreover, with a VPN your client has access to all your home network while with this option you can limit exactly who has access to what service/machine.

# Prerequisites
* OctoPod 3.28 or newer
* [Cloudflare Account](https://www.cloudflare.com/) (with a free plan is enough)

# Setup
1. Follow this [Cloudflare Tunnel Easy Setup](https://www.crosstalksolutions.com/cloudflare-tunnel-easy-setup/) guide as a starting point. By the end of the previous guide, users are going to be able to use a browser to connect to OctoPrint from outside your home. We need to do a few more steps to let OctoPod also connect to your OctoPrint
2. Create a new Service Token by going to Access -> Service Auth. You can call the new token "OctoPod Token". Make sure to copy __CF-Access-Client-Id__ and __CF-Access-Client-Secret__. You will need that information later
3. Make sure you already have an "Access Group" that includes the email addresses of people you want to let connect directly to OctoPrint using a browser. Next, under "Include" add a _Selector_ for _Service Token_ and select the token you created in the step 2
4. Go back to Access -> Applications. Edit the application you created in step 1 and this time add a new Policy. You can call it "OctoPod Token". Select __Service Auth__ under Action. Under _Create additional rules_ select _Service Token_ and select the token you created in step 2
5. Open a browser and go to your OctoPrint instance. Open Settings and go to API. Make sure to have a check next to _Allow [Cross Origin Resource Sharing (CORS)](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)_. Restart OctoPrint

To access your camera from outside you will also want to create an Application and proper Tunnel->Public hostname.

The last steps are done in OctoPod. You will need to add a new printer by following these steps:
1. Go to Settings in OctoPod and click on Printers and click + on the top right. You can select "OctoPrint - Application Key" (recommended) or "OctoPrint - Global API Key"
2. __Make sure to use HTTPS__ in the printer hostname. The printer hostname has to match what you created in Cloudflare when you added a 
Public hostname when you configured the tunnel. You will run into some issues if you use HTTP so _please use HTTPS_.
3. You should be fine leaving _HTTP Authentication_ empty since no reverse proxy should be used in this setup
4. Under _Additional Headers_ you will need to enter the secret sauce. Copy __CF-Access-Client-Id: your-value-from-step-2 , CF-Access-Client-Secret: your-value-from-step-2__ and of course replace _your-value-from-step-2_ with the corresponding values from step 2 from the previous section. As you can see client_id and client_secret are now passed as headers to make the magic work. Include both and separate by comma as shown in bold text.

You are all done. Finish adding the new printer and give it a go.

# Troubleshooting
* I see a "Not refreshing" red error message in OctoPod. When I click on the (?) I see the error message "Invalid HTTP upgrade (301)". 
  * Fix: Go to OctoPod Settings -> Printers and edit the printer's hostname. Replace _HTTP_ with __HTTPS__ and save.
* I see a "Not refreshing" red error message in OctoPod. When I click on the (?) I see the error message "Invalid HTTP upgrade (403)". 
  * Fix: Go to OctoPrint Settings -> API. Check _Allow [Cross Origin Resource Sharing (CORS)](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)_ and restart OctoPrint. After OctoPrint restarted you will need to close and open OctoPod (or switch between printers)