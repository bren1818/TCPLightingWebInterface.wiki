---In Progress Not Complete
# Let's Encrypt SSL Certificates
If you are exposing a server to the internet for services like IFTTT encrypting your communications with an SSL certificate is a good idea.  Fortunately the [Let's Encrypt](https://letsencrypt.org/) project provides us a free way to do this.

We will be using the [certbot client](https://certbot.eff.org) from the [Electronic Frontier Foundation](https://www.eff.org/)

Certbot has a prepackaged app for Raspbian that can automatically configure Apache to use the new certificate.

First install the package 

`sudo apt-get install python-certbot-apache`




