# HBG3 BY MLord
https://rtr.ca/hbg3/ 
wiki by me using information gathered from Mark's site and the CloudyNights forum posts - this is not the official site)
## Hardware list
  * ESP32 Dev board [[https://m.aliexpress.com/item/1005001648850998.html|£4.50 AliExpress]]
  * 90 degree RJ12 [[https://www.aliexpress.com/p/order/detail.html?orderId=8175379159411531|10 for £2.50]]
  * 5v Buck [[https://www.aliexpress.com/p/order/detail.html?orderId=8175379159471531|£2.92 AliExpress]]
  * 2 position switch [[https://m.aliexpress.com/item/1005003938407295.html|20 £2.41]]
  * Nunchuck port - [[https://www.aliexpress.com/p/order/detail.html?orderId=8175379159491531| £2.51 AliExpress]]
  * OLED Display - [[https://www.ti.com/content/dam/videos/external-videos/8/3816841626001/6235789966001.mp4/subassets/basics-of-i2c-the-i2c-protocol-presentation.pdf|I2C info]] [[https://www.aliexpress.com/p/order/detail.html?spm=a2g0n.order_list.order_list_main.11.21ef1802WWzXsc&orderId=8175379159431531|£2.61 on AliExpress]]
  * Decent USB micro cable
  * GPIO pins [[https://www.aliexpress.com/p/order/detail.html?orderId=8175379159451531|£2.88 AliExpress]]
  * [[HBG3 RJ12 cable|RJ12 6P6C cable - reversed, not straight through]]
  * [[HBG3 OLED switch|Momentary switch for OLED page switching?]]
https://rtr.ca/hbg3/parts.html
  * GPS module (Beitian BE-180) optional as some phone apps can provide location info [[https://m.aliexpress.com/item/1005004405692761.html|£14.21 AliExpress]]
## Software for initial ESP32 flash
  * Download prebuilt Arduino zip (recommended)
    * [[http://feral.rtr.ca/HBG3_Arduino_Linux64.tgz|HBG3_Arduino_Linux64.tgz - Linux 64]]
    * [[http://feral.rtr.ca/HBG3_Arduino.zip|HBG3_Arduino.zip - Windows]]
MS-Windows users will need to install the Universal CP210x Serial Port drivers (either [[https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads|from here]], or using the copy included in the provided Arduino .ZIP archive above). Extract the driver ZIP contents, then right-click on the extracted silabser.inf file, and click INSTALL. You should now be able to connect the HomeBrew USB to the PC and see it be assigned a COM port. Linux users (of course!) will already have the driver (built into the kernel)
  * [[Install Arduino on Raspberry Pi]]
  * [[Windows flash file directly]]
[[https://rtr.ca/hbg3/history.html|Version history]]

## Firmware updates
  * [[https://rtr.ca/hbg3/history.html|Version history]]
  * Bin file - Windows direct flash
  * [[hbg3.txt - Arduino sketch file]]
  * [[HBG3 OTA Update]]

## Test the flash
Before soldering into a fixed unit it is recommended to ensure the ESP32 Dev board is not faulty. With the board on its own and the HBG3 file flashed it will give an indication of success by broadcasting a direct WiFi SSID and Bluetooth connection. 
  * Power on board
  * Single Blue flash = flashed board
  * Multi Blue flash = flashed board connected to mount
  * Scan for Bluetooth or WiFi broadcast
     * As no Red or Blue switches are added before assembly the default is MUSB off and WiFi in direct (AP) mode

## Switches, buttons and LEDs
**HBG3 switches**
  * Blue switch = MSUB toggle
     * Up On - The HBG3 normally turns off WiFi and/or Bluetooth when not in use (eg. Bluetooth off when using WiFi, etc.). The MUSB switch also acts as an RF-Kill switch, turning off both Bluetooth and WiFi when in the "on" position
     * Down OFF - When not in Mount-USB mode the USB port on the HBG3 is available for Telnet (or use with PC applications?)
  * [[hbg_wlan_mode_red_switch|Red switch]] = WiFi manager
      * Up for 'Access Point mode' that is actually **Client Mode** to connect to a network
      * Down for 'Direct WiFi mode' where it broadcasts its own SSID, as an **Access Point**
   * [[HBG3 OLED switch|OLED screen cycle button]]
       * WiFi information (Default, no press required to get this at boot)
       * GPS information
       * OTA Update - press to update (resets OLED to WiFi info after checking)
       * QR code page
       * Blanking page

**ESP32 Dev buttons**
   * EN (Reset)
   * BOOT
BOOT and RESET/EN buttons to put the board in flashing mode or reset (restart) the board. Some boards don’t have the BOOT button. Usually, these boards go into flashing mode automatically.

**HBG3 LEDs**
There are two LEDs on the HBG3
  * The Red LED lights up when the unit has power
  * The Blue LED flashes once briefly at power-on and then later blinks three times in succession to indicate a working connection to a Celestron mount. It also turns on longer when confirming saving of a Focus preset in standalone mode
## Connectivity
  * [[hbg_wlan_mode_red_switch|WiFi on home network]] or phone hotspot
    * 802.11n 2.4GHz WiFi, compatible with any software that understands "Celestron WiFi" as a connection method, including CPWI, SkyPortal, and SkySafari+ or SkySafari-Pro. Functionality is a superset of that provided by Celestron's own third-generation SkyPortal/SkyQLink WiFi adapters, and a mechanical switch is used to select between what Celestron calls "Direct Connect" (server), and "Access Point" (client) modes of operation
  * [[HBG3 Bluetooth|Bluetooth]]
    * Bluetooth Classic, which connects with SkyPortal/SkySafari on an Android device, through the assistance of a 3rd-party Android app to bridge the connection from Bluetooth to TCP/IP. This then appears to the apps as "Celestron WiFi" in "Access Point" mode. [[https://www.cloudynights.com/topic/854327-homebrew-gen3-pcb-wifibtgpsmusbrelay/?view=findpost&p=12429076|Click here]] for detailed information on using Android Bluetooth. Bluetooth tends to be more reliable than WiFi, because of lower bandwidth and better tolerance of device power-saving mechanisms. CPWI can connect also to Bluetooth as a "Serial" or "USB" connection. [[https://www.cloudynights.com/topic/771272-using-skyportal-or-skysafari-over-homebrew-bluetooth-aux-connection/page-2#entry11125062|More Bluetooth info here]]
  * Direct USB
    * Direct wired USB, aka. "Mount-USB" (or "MUSB"), giving CPWI and other software a solid connection to the mount without the interference issues that can arise with 2.4GHz wireless connections. A mechanical switch is used to select this mode of operation prior to power-on of the HBG3. The computer's operating system must have device drivers installed for the Silicon Labs CP210x USB-Serial adapters
 
## Additional features
  * GPS
    * There is provision for an optional $20 GPS receiver module (eg. Beitian BE-180), which adds fully compatible multi-system GPS functionality at a fraction of the cost of the Celestron "SkySync" unit, with a much more modern chipset and better reception. Use of a GPS eliminates tedious and error-prone data entry for Time, Date, and Location prior to aligning the mount each session when used with a Celestron hand-controller or CPWI software
  * [[hbg3 Wii Nunchuck|Wii Nunchuck port]]
    * Slew and focus mode
      * hold Z for faster slew
      * Hold C for focuser control
    * Focuser only mode achieved by holding both buttons in S&F mode
  * OLED display
    * There are dedicated mounting holes for direct attachment of a small I2C OLED display. This will show various screens of status information and an associated momentary contact button. This same button is also used to adjust the Dew Heater control settings. A 0.96" white OLED is recommended, with red filter material fastened over the display
      * enables toggling through the sequence of screens
      * changing some settings, updating firmware
      * even turning off the display.  
  * [[hbg3 dew heater control|Smart 2X DewHeater controller]]
  * [[HBG3 Relay Mode]] - Wifi Relay for Nexstar+ or StarSense handset
  * [[HBG3 Mount Reversed]] for switching sides
  * [[hbg3 focus motor|Celestron Focus Motor in standalone mode]]
  * [[HBG3 Starsense Align Autoguide]]
  * CFM **NOT SUPPORTED**
    * Use of Celestron Firmware Manager (CFM) is not tested and not supported via the HBG3 (too risky!). The unit actively tries to prevent such use. MCUpdate and HCUpdate are also NOT supported
GPIO holes to be defined
  * 2x I2C channel for heaters
  * Tx, Rx, Busy,5v, [[HBG3 focuser|Gnd and RAW]] [[HBG3 Additional RJ12 port]]
  * A, B, C, D ? (Ask Mark)

## Telnet and Serial console

  * Telnet connect by IP from either type of WiFi connection to TCP port 3000 on the HBG3
  * Serial console by USB connection. Arduino IDE (top, Right)
 
Used for updating the internal firmware and also for monitoring/debugging the behaviour of the mount and accessories with a serial terminal program (115200bps).

Commands include:
  * Begin with the **help** command! (both) 
  * **get all** command to view settings
  * **ota_update** to update firmware when using a direct WiFi connection (both)
  * **set** to change them individually
  * **load defaults** (followed by "save") reverts everything to "factory defaults"
  * **save** command makes any changes permanent
  * [[hbg_wlan_mode_red_switch|Setting the WiFi SSID for Direct connect]]
  * 'G' to toggle display of GPS NMEA sentences
  * 'n' to show detailed Nunchuck information
  * 'v' verbose tracing of AUX bus and other activity

Other commands that come and go as needed. 

## Using it

  * Connect HBG3 to Aux port (or controller port) with a reversed RJ12 cable - not straight through
    * If only a 4 wire RJ12 wire is available power the module from USB
  * Applications confirmed and method
    * CWPI
      * MUSB enabled (turns WiFi and Bluetooth off)
      * Connect to Mount
      * Power on and connect USB cable to PC
      * Open CPWI and choose connection > USB
    * Celestron StarSense App
    * SkyPortal
    * Sky Safari
    * Stellarium+ Star map (contacted app dev)
     * WiFi (either) IP to port 3000
  * USB in MUSB mode for CPWI
  * Bluetooth USB connection for CWPI
  * Connect Android to the HBG3 by Bluetooth - requirement for an additional app to manage port

[[HBG3 Questions and answers from Cloudy nights forum]]
