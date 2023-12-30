## OTA Update

Connect the HBG3 to a WiFi network with an internet connection and use the OLED button to toggle to the Update screen.

* Set the HBG3 into a WiFi mode with Internet
* Press button to get to update screen
* Long press to check for and install an update if available

If a button is not available/installed, toggling the OLED is not possible (if an OLED is even installed) so use a Telnet session.

## Android Telnet to update
Ensure you have v8.1 or higher. The easiest way to update is the using Over The Air update from a Telnet session. I prefer JuiceSSH and with the paid for version to save settings.

* Power on the HBG3 with WiFi in Client (not direct) mode - Switch up, an Internet connection is required
* Ensure your Telnet device is on the same network
* Scan the network to get the IP address of the HBG3 using Fing app or Network Analyzer app
* Connect to HBG3 using the IP, Telnet and port 3000
* Run **ota_update**

## Arduino IDE to update
If you have to full package you will only need the update file dumped in the sketches folder and renamed, in its own folder. 

* Upload to overwrite

## Serial connection
Using Arduino IDE console or https://serial.huhn.me/ from a browser when the HBG3 is connected by WiFi to an Internet connected network.

Send ota_update

***

Dumped from [Here](https://www.cloudynights.com/topic/854327-homebrew-gen3-pcb-wifibtgpsmusbrelay/page-28#entry12939791)

HBG3 running v8.1 or higher. Less than this will need to update to v8.1/v8.2 the old way before being able to use the new mechanism.

Actually, it's an "over the internet" update scheme.  Once running v8.1 or newer, the HBG3 must then be connected to the internet via a local WiFi access point.  So use the serial/debug monitor, or SkyPortal/SkySafari, to first configure [[hbg_wlan_mode_red_switch|wireless access point mode using the Red switch]]

Connect to the [[HBG3 by Telnet]] and issue the command. An update will be displayed on the OLED if one is connected

   ota_update

----

WIP

With that out of the way, one then just issues the new "ota_update" command from the serial/debug monitor.  Or, if equipped with OLED and button, press the button a few times until the new OTA Firmware Update screen appears, and then follow the directions given there.  It will pull down whatever the latest firmware version is, and install it.  Should Something Bad™ happen in the process, the HBG3 will continue to run with whatever firmware it had from before the update attempt.

This release REQUIRES a settings change in the Arduino IDE:

    Tools --> Partition Scheme:  "Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)"

So.. a bit of a nuisance getting v8.1/v8.2 installed perhaps, but going forward things should be much, much simpler.

The full .ZIP and .TGZ Arduino packages are here:  https://feral.rtr.ca/

and the binary flasher for MS-Windows is here:  https://rtr.ca/hbg3/flashing 

Please update now!

EDIT:  Once one has firmware version v8.1/v8.2 (or newer) installed, there will be no need to ever again download the source and build/upload with the Arduino IDE.  Finally, a simple way to distribute firmware binaries with no installer software needed!