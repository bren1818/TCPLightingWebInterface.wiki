## System Requirements 
At it's most basic all this project needs is a working Apache installation with PHP installed with the xml and curl extensions
> While this project will most likely run with any webserver that works with PHP it has only been tested in environments running Apache

The majority of our instructions will focus on using Raspbian on a Raspberry Pi 3 B or a Pi Zero W (we provide a [walk through](https://github.com/bren1818/TCPLightingWebInterface/wiki/Raspberry-Pi-Setup)). But for any users comfortable with Linux will easily transfer to other flavours. 

Basic instructions are also provided for a windows based installation using the [XAMPP Platform](https://www.apachefriends.org/index.html).

## Installation for Apache on Raspbian
> These instructions assume installation on a Raspberry Pi setup as described in our [walk through](https://github.com/bren1818/TCPLightingWebInterface/wiki/Raspberry-Pi-Setup). Other Linux/Debian type operating systems will be similar

### Install GIT and Clone the TCPLightingWebInterface Respository
`sudo apt install git`

Change to your home directory

`cd /home/pi`

Clone the repository

`git clone https://github.com/bren1818/TCPLightingWebInterface.git`

You now have a copy of the base website

Change to the public_html of your virtual host if you created one i.e.

`cd /var/www/html/lighting.local/public_html`

or the default html directory if you didn't

`cd /var/www/html/`

copy the cloned project to this directory

`cp -R /home/pi/TCPLightingWebInterface/* .`

Edit the variables inconfig.inc.php as described in the [config.inc.php Customization](https://github.com/bren1818/TCPLightingWebInterface/wiki/Installation#configincphp-customization) section below

`vi config.inc.php`

If you plan to use the [IFTTT Integration](https://github.com/bren1818/TCPLightingWebInterface/wiki/IFTTT-Integration)  also copy the .htaccess file

`cp -R /home/pi/TCPLightingWebInterface/.htaccess .`

Edit .htaccess as described in the [IFTTT Integration](https://github.com/bren1818/TCPLightingWebInterface/wiki/IFTTT-Integration) documentation

`vi .htaccess`

Create blank config files and make them writeable by the web server

```
touch tcp.token
chmod 777 tcp.token
touch sched.sched
chmod 777 sched.sched
touch schedule.actioned
chmod 777 schedule.actioned
```

## Installation for Apache on XAMPP Windows
> If you installed XAMPP using the defaults it created your document root at C:\xampp\htdocs

Download a copy of the project

![](https://user-images.githubusercontent.com/23568795/33867602-6c5a7f38-dec3-11e7-848c-dcdfe043231e.png)

Extract the files and place them in your document root. The htdocs folder should look something like

![](https://user-images.githubusercontent.com/23568795/33867601-6c3c5bca-dec3-11e7-8683-501d1f71be68.png)

Edit the variables in config.inc.php as described in the [config.inc.php Customization](https://github.com/bren1818/TCPLightingWebInterface/wiki/Installation#configincphp-customization) section below

If you plan to use the [IFTTT Integration](https://github.com/bren1818/TCPLightingWebInterface/wiki/IFTTT-Integration) edit .htaccess as described.  Otherwise delete it



## config.inc.php Customization
To achieve local control of your lights generally only one variable must be edited

`define("LIGTHING_BRIDGE_IP", "192.168.1.TCP");` 

Edit 192.168.1.TCP to be the address of TCP Connected Bridge

If you want to test or only intend to use local control you can jump to [Syncing the Gateway](https://github.com/bren1818/TCPLightingWebInterface/wiki/Installation#syncing-the-gateway)


> Unless otherwise noted Variables are boolean values. (0 & 1)

All Variables have comments describing their function extended descriptions will listed below for a few of them

* `define("LOCAL_URL", "http://localhost");`
  * If you have completed the Advanced Server setup you will want to change this url to the one you defined in the virtual host setup i.e. http://lighting.local
* `define("USE_TOKEN_FILE", 1);`
  * If you would rather not use an external file to hold the token set this value to 0
  * When you run [the gateway sync](https://github.com/bren1818/TCPLightingWebInterface/wiki/Installation#syncing-the-gateway) you will need to populate `define("TOKEN", "PASTE_TOKEN_HERE_IF_NOT_USING_TOKEN_FILE");` with the code that is generated

Variables related to [IFTTT Integration](https://github.com/bren1818/TCPLightingWebInterface/wiki/IFTTT-Integration) and [the Scheduler](https://github.com/bren1818/TCPLightingWebInterface/wiki/Setting-up-the-scheduler) are described in the setup information for those functions

## Syncing the Gateway
Once the files are installed open the URI of your new server in your browser of choice i.e. http://192.168.1.4

You should see an image like the one below.
![](https://user-images.githubusercontent.com/23568795/33868112-aca2a7c0-dec6-11e7-87f7-1354f3e1efa5.png)