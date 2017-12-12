

## No Wi-Fi after OS Install (Pi Zero W)
> Sometimes after initial install we have found that the Wi-Fi configured during install is not available we can re-enter the connection information in raspi-config

`sudo raspi-config`

Then use up/down and enter to move through the menus
* 2 Network Options
* N2 Wi-Fi
* Type Your SSID (Wi-Fi network name) Then hit Enter/Return
* Type Your Wi-Fi password Then hit Enter/Return

Once you return to the main menu. Tab to finish and hit Enter/Return

You will most likely need to reboot to establish Wi-Fi connection

`sudo shutdown -r now`
