# What is IFTTT?
IFTTT: (**IF** **T**his, **T**hen **T**hat) is a web service that helps connect devices and other web services together through chains of simple conditional statements, called applets. These applets can then perform functions and provide interactivity beyond the scope of the original devices and services.

***

# config.inc.php Variables

> We will need to edit the config.inc.php variables related to IFTT first

`define("ALLOW_EXTERNAL_API_ACCESS", 1);`

Setting this variable to 1 enables the API: without it IFTTT cannot be used

`define("EXTERNAL_DDNS_URL", "http://your-address.ddns.net");`

Set this to the DDNS hostname you chose in the Dynamic DNS setup (or a private domain name if you have one)

`define("REQUIRE_EXTERNAL_API_PASSWORD", 1); //require a password for external (non lan) use IE for IFTTT? (1 = true, 0 = false)`

It it recommended that you enable the external password option. That way if someone stumbled onto the url for you api file the system will not attempt to process any lighting control commands if the password is incorrect

`define("EXTERNAL_API_PASSWORD", "P@ssW0rd");	//set what the password should be`

Set the password if you enabled it above. Replace P@ssW0rd with your own

`define("RESTRICT_EXTERNAL_PORT", 1); //if request is an external (API) user, should they only be on a specific port? (1= yes, 2=no)`

If set will ignore any requests no coming in on the port defined below. While this scenario is unlikely this provides an extra check against an apache or firewall misconfiguration

`define("EXTERNAL_PORT", 443); //if you wish to use an alternate external port change this number to the corresponding port number`

The default external port assumes HTTPS on 443. If for some reason you need to change the port you will need to reconfigure apache to listen on that alternate port as well

# Creating an IFTTT applet
> Before beginning you need an account with [IFTTT](https://ifttt.com)

1. Go to [IFTTT.com](https://ifttt.com) click on ![GetMore](https://user-images.githubusercontent.com/23568795/64641002-79afe000-d3c8-11e9-98d0-ca930078b839.png) 

2. Scroll down to find ![CreateYourOwn](https://user-images.githubusercontent.com/23568795/64641080-a4019d80-d3c8-11e9-999c-730b585bc78f.png)


3. Then click on +this

![](https://user-images.githubusercontent.com/23568795/34077711-054cc77c-e2d0-11e7-9d5c-62f7e6f252ad.png)

4. This is where you’ll want to select your Trigger – IE a Google Home or Amazon Echo. This tutorial assumes a Google Home. Search for and Select “Google Assistant”.

![](https://user-images.githubusercontent.com/23568795/34077709-050a8b5a-e2d0-11e7-83c4-3bba3ed30c5d.png)

5. Choose: “Say a Simple Phrase” 

![](https://user-images.githubusercontent.com/23568795/34077707-04d62c0c-e2d0-11e7-96f6-c385ab4f3efa.png)

> Other options will work like **Say a phrase with a number** with the dim command

6. Configure the Simple Phrase as you see fit. For example, an action I’d like is to be able to say “Hey Google Turn on the Kitchen Lights”.

![](https://user-images.githubusercontent.com/23568795/34077708-04ef6e10-e2d0-11e7-8ea5-aab2202859a0.png)

7. Once you’ve configured the trigger, the next step is to configure the “that”. Click on the +that.

![](https://user-images.githubusercontent.com/23568795/34077710-05336976-e2d0-11e7-94c9-cfd4f298cb84.png)

8. Search for and Select “Web Hooks” 

![](https://user-images.githubusercontent.com/23568795/34077712-05661a74-e2d0-11e7-8c9c-34a92b9b5e65.png)

9. Webhooks currently only has one option (“Make a web request”). Select it.

![](https://user-images.githubusercontent.com/23568795/34077713-057f6b32-e2d0-11e7-9c33-62c4e662e5f5.png)

10. Got back to the TCPLightingWebInterface page and select **IFTTT Query Builder** at the top of the screen

![](https://user-images.githubusercontent.com/23568795/34077778-51dd8778-e2d2-11e7-9e43-efaf468c35a2.png)

11. Next select the Device, Room or Scene from the dropdown list that you would like to control

![](https://user-images.githubusercontent.com/23568795/34077783-6b793baa-e2d2-11e7-8161-2f3f617705d7.png)

12. The Query Builder will automatically generate the api urls for On and Off. As well it generates **Phrase with Number** commands for setting bulb intensity

![](https://user-images.githubusercontent.com/23568795/34077850-5efdfe0a-e2d3-11e7-940e-339b1db20c74.png)

13. Paste the generated link into the “URL” Box of the webhook form. Leave the Method as GET and click “Create action”.

![](https://user-images.githubusercontent.com/23568795/34077714-0597c060-e2d0-11e7-9ed4-f22c443bdf61.png)

14. You should now be able to use the command you created. It is recommended that you at least create an On and Off action for any bulbs, rooms, scenes you wish to control

> Continue creating IFTTT applets for any additional lights you wish to control

#### At this point installation is complete.  