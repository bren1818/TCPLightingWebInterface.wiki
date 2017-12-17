# What is IFTTT?
IFTTT: (**IF** **T**his, **T**hen **T**hat) is a web service that helps connect devices and other web services together through chains of simple conditional statements, called applets. These applets can then perform functions and provide interactivity beyond the scope of the original devices and services.

***


> While generally self explanatory we will go through the config.inc.php variables related to IFTT first


# config.inc.php Variables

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

The default external port assumes HTTPS on 443. If for some reason you need to change the port you will most likely need to reconfigure apache to listen on that alternate port as well

# Creating an IFTTT applet
> Before beginning you need an account with [IFTTT](https://ifttt.com)

1. Go to [IFTTT.com](https://ifttt.com) click on ![](https://user-images.githubusercontent.com/23568795/34077705-04a42cde-e2d0-11e7-972e-2573eb6ceb4f.png) then ![](https://user-images.githubusercontent.com/23568795/34077706-04bcc4c4-e2d0-11e7-95cd-29f6beffd739.png)

2. Then click on +this

![](https://user-images.githubusercontent.com/23568795/34077711-054cc77c-e2d0-11e7-9d5c-62f7e6f252ad.png)

3. This is where you’ll want to select your Trigger – IE a Google Home or Amazon Echo. This tutorial assumes a Google Home. Search for and Select “Google Assistant”.

![](https://user-images.githubusercontent.com/23568795/34077709-050a8b5a-e2d0-11e7-83c4-3bba3ed30c5d.png)

4. Choose: “Say a Simple Phrase” 

![](https://user-images.githubusercontent.com/23568795/34077707-04d62c0c-e2d0-11e7-96f6-c385ab4f3efa.png)

> Other options will work like **Say a phrase with a number** with the dim command

5. Configure the Simple Phrase as you see fit. For example, an action I’d like is to be able to say “Hey Google Turn on the Kitchen Lights”.

![](https://user-images.githubusercontent.com/23568795/34077708-04ef6e10-e2d0-11e7-8ea5-aab2202859a0.png)