# What is IFTTT?
IFTTT: (**IF** **T**his, **T**hen **T**hat) is a web service that helps connect devices and other web services together through chains of simple conditional statements, called applets. These applets can then perform functions and provide interactivity beyond the scope of the original devices and services.

***


> While generally self explanatory we will go through the config.inc.php variables related to IFTT first


# config.inc.php Variables

`define("ALLOW_EXTERNAL_API_ACCESS", 0); //Allow outside access (Non Lan) (1 = true, 0 = false)`

`define("EXTERNAL_DDNS_URL", "http://your-address.ddns.net");`

`define("REQUIRE_EXTERNAL_API_PASSWORD", 1); //require a password for external (non lan) use IE for IFTTT? (1 = true, 0 = false)`

`define("EXTERNAL_API_PASSWORD", "P@ssW0rd");	//set what the password should be`

`define("RESTRICT_EXTERNAL_PORT", 1); //if request is an external (API) user, should they only be on a specific port? (1= yes, 2=no)`

`define("EXTERNAL_PORT", 443); //if you wish to use an alternate external port change this number to the corresponding port number`
