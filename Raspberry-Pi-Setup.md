Want to make your TCP Bulbs smart again? This can be done for as little as 35$ using a Raspberry Pi Zero W, this project and IFTTT.
> These instructions apply equally to a Pi Zero W or a Pi 3 Model B: they may work on other models but have not been tested. Success has been had with this [Raspberry Pi Zero W Starter Kit](https://www.amazon.com/CanaKit-Raspberry-Wireless-Starter-Official/dp/B06XJQV162)
 

# OS Installation
## NOOBS (**N**ew **O**ut **O**f the **B**ox **S**oftware)
These instructions assume the use of the Raspberry Pi Foundation's quick install tool NOOBS. NOOBS is preloaded on the kit linked above or it can be downloaded from the [NOOBS](https://www.raspberrypi.org/downloads/noobs/) webpage.

1. Boot up with NOOBS SD card inserted
	* Initial formatting and setup will occur
2. Change KB and Language as appropriate
	* Raspian defaults to the UK keyboard layout
3. Connect to Wi-Fi using the menu option at the top
	* Because we didn't have network on startup and depending on if your NOOBS install is the Offline or Network only installer you may see only two or no options for install. In either instance the item we need is not available
4. Restart your R-Pi (power pull unless case has reset button)
	* Now that you have internet access there are more options
5. Choose Raspian Lite and install
	* Depending on your internet and SD card speed this can take awhile

## Raspian First Run Configuration
This section is optional but highly recommended
> The default username/password for a Raspberry Pi are pi/raspberry

### Raspian comes with a basic configuration tool called raspi-config

`sudo raspi-config`

Change default password
* 	Choose Option 1 to set a new password

Change default hostname
* 	Choose Option 2 to and type a new hostname

Enable SSH server
* 	Choose Option 5 – Interfacing Options
* 	Select SSH
* 	Choose Yes
* 	Select OK

Exit Raspi-config
* 	Choose Finish
* 	Reboot if requested

### OS Update
Even on a fresh install there are security updates available it’s recommended they be updated before installing packages

`sudo apt update && sudo apt upgrade`

Once complete reboot

`sudo shutdown -r now`

### Set a Static IP
Rather than re-invent the wheel see: 
[https://www.modmypi.com/blog/how-to-give-your-raspberry-pi-a-static-ip-address-update](https://www.modmypi.com/blog/how-to-give-your-raspberry-pi-a-static-ip-address-update)



***
> If you enabled SSH in the optional section you can now configure your Raspberry Pi remotely, using an SSH client:
> [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) is recommended for windows. MacOS and Linux have built-in clients

# Basic Web Server Setup - TCPLightingWebInterface Only


## Install Apache and PHP
> The instructions below assume a basic knowledge of the vi text editor. It's use can be substituted by the editor of your choice 

### Apache

`sudo apt-get install apache2 apache2-utils`

> While not required we will make a small security tweak to Apache so that it doesn't broadcast a bunch of version information. While this doesn't secure your server in any way. By not making that information available to would be hackers, it can reduce your appeal as a target.

`sudo vi /etc/apache2/apache2.conf`

add the lines below to the end of the file. They will take affect when we restart Apache after the PHP install

```
ServerSignature Off
ServerTokens Prod
```

Change Permissions on the html directory so the pi user ID has read/write/execute permissions and the Apache server has read/execute. 

```
sudo chmod 755 -R /var/www/html
sudo chown -R pi:www-data /var/www
sudo chmod u+rxw,g+rx-w,o-rwx /var/www
```

### PHP
`sudo apt-get install php libapache2-mod-php php7.0-curl php-xml php-pear php7.0-mysql php7.0-cgi`

Restart Apache to recognize the PHP installation:

`sudo /etc/init.d/apache2 restart`


## Installation Complete
You should now have a fully functioning webserver capable of running the TCPLightingWebInterface

The project files should be placed in **_/var/www/html_**


# Advanced Web Server Setup - Full LAMP Stack With Virtual Hosts
By configuring virtual hosts you can host multiple independent websites on the same server

> If you are planning to use a Dynamic DNS provided hostname. It is recommended to go through our [Dynamic DNS Setup](https://github.com/bren1818/TCPLightingWebInterface/wiki/Dynamic-DNS-Setup) before continuing
## Install Apache, Maria-DB and PHP
> The instructions below assume a basic knowledge of the vi text editor. It's use can be substituted by the editor of your choice 

### Apache

`sudo apt-get install apache2 apache2-utils`

> While not required we will make a small security tweak to Apache so that it doesn't broadcast a bunch of version information. While this doesn't secure your server in any way. By not making that information available to would be hackers, it can reduce your appeal as a target.

`sudo vi /etc/apache2/apache2.conf`

add the lines below to the end of the file. They will take affect when we restart Apache after the PHP install

```
ServerSignature Off
ServerTokens Prod
```

By default, Apache listens on all IP addresses available to it. For all steps below, replace **lighting.local** with your domain name.

Create a copy of the default Apache configuration file for your site:

`sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/lighting.local.conf`

Edit the new lighting.local.conf configuration file: 
* 	Uncomment ServerName and replace lighting.local with your site’s IP or Fully Qualified Domain Name (FQDN). 
* 	Enter the document root path and log directories as shown below
* 	Add a Directory block before \<VirtualHost>:

`sudo vi /etc/apache2/sites-available/lighting.local.conf`

Example:
```
<Directory /var/www/html/lighting.local/public_html>
       Require all granted
</Directory>
<VirtualHost *:80>
        ServerName lighting.local
        ServerAlias www.lighting.local
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/lighting.local/public_html
        ErrorLog /var/www/html/lighting.local/logs/error.log
        CustomLog /var/www/html/lighting.local/logs/access.log combined
</VirtualHost>
```

The file example above has all comment sections removed for brevity; you may keep or remove the commented areas as you see fit. The ServerAlias directive allows you to include multiple domain names or subdomains for a single host. The example above allows visitors to use **lighting.local** or **www\.lighting.local** to navigate to this virtual host.

Create the directories referenced above:

`sudo mkdir -p /var/www/html/lighting.local/{public_html,logs}`

Make sure that you do not put space after the comma between public_html and logs because it will create a folder named {public_html, and will cause an error when you reload Apache.

Change Permissions on the html directory so the pi user ID has read/write/execute permissions and the Apache server has read/execute. 

```
sudo chmod 755 -R /var/www/html
sudo chown -R pi:www-data /var/www
sudo chmod u+rxw,g+rx-w,o-rwx /var/www
```

Link your virtual host file from the sites-available directory to the sites-enabled directory:

`sudo a2ensite lighting.local.conf`

Disable the default virtual host to minimize security risks:

`sudo a2dissite 000-default.conf`

Restart Apache:

`sudo /etc/init.d/apache2 restart`

### Maria-DB
Maria-DB AKA MySQL is not needed for this project but is useful if you want to use this server for other things

`sudo apt install mysql-server`

**Secure the Database**

`sudo mysql_secure_installation`

* Hit enter when prompted for the password, as there is no default root password.
* Hit enter to set a new password
  * Type the new password, hit enter
  * Re-type the password, hit enter
* Hit enter for each of the remaining prompts

**Create a Database**

Log into MySQL:

`sudo mysql -u root`

Create a database and a user with permissions for it:

> In this example, the database is called webdata, the user: webuser, and password: password:

```
CREATE DATABASE webdata;
GRANT ALL ON webdata.* TO 'webuser' IDENTIFIED BY 'password';
```


### PHP
`sudo apt-get install php libapache2-mod-php php7.0-curl php-xml php-pear php7.0-mysql php7.0-cgi`

Restart Apache to recognize the PHP installation

`sudo /etc/init.d/apache2 restart`


## Installation Complete
You should now have a fully functioning webserver capable of running the TCPLightingWebInterface

The project files should be placed in **_/var/www/html/lighting.local/public_html_**

