Navigate to the Lighting Scheduler page of the web app. 

Setup your schedule using the GUI.  Setup the Scheduler to run as a Windows Task or Cron as outlined below.

# Windows

Import the 'Sample Windows Task Scheduler file.xml' into Task Scheduler. Set it to run the 'runSchedule.bat' every minute. Ensure that the runSchedule.bat file points to your php binary and the runSchedule.php file.


# Raspberry Pi / Linux

Login to your system as root. At the command line enter the following: `sudo crontab -e` - this will open the crontab editor.

Once in the crontab, add the following line:

`* * * * * /usr/bin/php /var/www/html/runSchedule.php > /home/pi/out.txt`

This will execute the runSchedule script every minute. Note, the smallest amount of time you can specify in a cron is a minute.

**/usr/bin/php is the path to your PHP binary
**/var/www/html/runSchedule.ph is the path to the runSchedule.php script file
** > /home/pi/out.txt isn't required it just outputs the output to a file.

If the cron is not running on your raspberry pi, try the following:

`vi /etc/rsyslog.conf`

then un-comment the following line:

`# cron.*                          /var/log/cron.log`

save and quit - then restart rsyslog by:

`/etc/init.d/rsyslog restart`

