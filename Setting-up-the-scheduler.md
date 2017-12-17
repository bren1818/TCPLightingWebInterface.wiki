Navigate to the Lighting Scheduler page of the web app. (It's at the bottom)

Setup your schedule using the GUI.  Setup the Scheduler to run as a Windows Task or Cron as outlined below.

# Windows

Import the 'Sample Windows Task Scheduler file.xml' into Task Scheduler. Set it to run the 'runSchedule.bat' every minute. Ensure that the runSchedule.bat file points to your php binary and the runSchedule.php file.


# Raspberry Pi / Linux

Login to your system. At the command line enter the following: `sudo crontab -e` - this will open the crontab editor.

Once in the crontab, add the following line:

`* * * * * /usr/bin/php /var/www/html/runSchedule.php > /home/pi/out.txt`

This will execute the runSchedule script every minute. Note, the smallest amount of time you can specify in a cron job is a minute.

**/usr/bin/php is the path to your PHP binary
**/var/www/html/runSchedule.ph is the path to the runSchedule.php script file
** > /home/pi/out.txt isn't required it just outputs the output to a file.

If the cron job is not running on your raspberry pi, try the following:

`vi /etc/rsyslog.conf`

then un-comment the following line:

`# cron.*                          /var/log/cron.log`

save and quit - then restart rsyslog by:

`/etc/init.d/rsyslog restart`

# config.inc.php Variables
`define("SAVE_SCHEDULE", 1);`

Enabling this will save your schedule to a file called sched.sched  

`date_default_timezone_set("America/Regina");`

Lookup up your timezone at http://php.net/manual/en/timezones.php this will let you create your schedules based on your local time

```
define("LATITUDE", 50.445211);
define("LONGITUDE", -104.618894);
```
To use the sunrise and sunset functions look up your own location at http://latlong.net

#### You are now ready to move on to [IFTTT Integration](https://github.com/bren1818/TCPLightingWebInterface/wiki/IFTTT-Integration)