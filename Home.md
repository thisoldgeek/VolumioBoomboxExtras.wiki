# Volumio Boombox Extras wiki
This repo contains add-on python scripts and files for volumio that offer extra functionality. These are functions that you might find in an internet music player:
* remote control GPIO on a raspberry pi
* rotary encoder used as a volume control and push-button for pause/play
* an SPI display, in this case a VFD

I had built a raspberry pi based DIY boombox in 2014 that I wanted to update to current software in March, 2020.
One of the options was using Volumio 2.7 for the base install. Volumio was feature-rich with must-haves for me:
* easy base install
* ability to connect to a wifi network other than your home net, via hostapd
* AirPlay to play music from IOS devices
* thousands of web radio stations available
* a plugin to run Pandora from volumio directly; Spotify also available for Premium subscribers
* an excellent web-based GUI you can use from computers, tablets or phones
* a robust community for support

## Version Note: 
This was tested to run on  volumio 2.7, which is based on Raspbian Jessie. Debian LTS support for Jessie ends June, 2020. As of March 4, 2020, the volumio team was hard at work getting volumio updated to Raspbian Buster, but it was not yet in general release.

## Note For Hifiberry Users:
Versions of volumio in late 2019 and early 2020 do NOT work with Hifiberry DAC Plus/Amp 2. [See this discussion on the volumio forum.](https://forum.volumio.org/hifiberry-dac-pro-sound-t13551.html) The problem appears to occur with at least volumio 2.692 through 2.729. Hifiberry does work in 2.619, and MAY work in versions between there and 2.692 - untested. You can find [a list of downloads for older volumio releases here](https://forum.volumio.org/older-volumio-versions-img-files-t7009.html)

For Hifiberry installation tips, see:[Amp 2 Settings with Volumio](https://support.hifiberry.com/hc/en-us/community/posts/360002286557-AMP2-Settings-with-Volumio) 

## LCD Display Note:
This git has software for running a Samsung 2 Line x 20 Character VFD. These are very hard to find and expensive if you can find one. If you want to use a character LCD, see the [github by dhrone.](https://github.com/dhrone/pydPiper)

This repo can be used as exanples for customizing volumio with your own python code for:
* GPIO - remote_extras.py: toggles GPIO pin on/off
* Custom remote control functions - remote_extras.py: changes display brightness 
* Rotary encoder - volumio_dial.py: uses sockets, clockwise: volume up;                  
  anti-clockwise:volume down; button press: play/pause toggle 
* sockets - vfd_now_playing.py: from getState, send artist and title to display


## Install volumio

Download the software from the [Volumio Get Started](https://volumio.org/get-started/) page and click on/follow the Volumio Quick Start Guide. You can enable/disable SSH access by going to this web page:

`http://volumio.local/dev/`

## GPIO Pin Assignments NEEDS UPDATING!!
* IR Remote Input - GPIO 18 and add to /boot/config.txt dtoverlay
* Rotary Encoder - Clockwise = GPIO 17; Anti-Clockwise = 27; Push Button = 22
* SPI/VFD - 

<img src="https://github.com/thisoldgeek/VolumioBoomboxExtras/blob/master/Samsung_VFD_Wiring.png" width="500" height="250">
<img src="https://github.com/thisoldgeek/VolumioBoomboxExtras/blob/master/IMG_0230.jpg" width="500" height="250">


## Custom Software
Required updates and installs:

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> sudo apt-get update  
 sudo apt-get install lirc git-core rpi.gpio python-lirc
 sudo apt-get install python-dev liblircclient-dev python-pip python-mpd    
 sudo pip install pyserial spidev pylirc2 socketIO-client-2  
 cd ~
 git clone https://github.com/thisoldgeek/VolumioBoomboxExtras
</code></pre>



## Remote
 Install the Volumio IR Remote Controller: Settings/Plugins/Search Plugins. 
 Enable the plugin.

 Software settings:
<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> 
 cd /boot  
 sudo nano userconfig.txt
 dtparam=spi=on     # VFD SPI
 dtoverlay=gpio-ir,gpio_pin=25 # IR Remote Control In

 cd /data/plugins/accessory/ir_controller/configurations  
 mkdir Adafruit # make a directory for your remote control profile  
 cd Adafruit  
 cp ~/VolumioBoomboxExtras/lircd.conf lircd.conf  
 cp ~/VolumioBoomboxExtras/lircrc /home/volumio/.lircrc
</code></pre>

To complete the remote control setup, return to Volumio:  
Settings/plugins/Installed Plugins/IR Remote Controller/Settings.                                        
Pick the profile for Adafruit (your remote control directory name) and click save.

Restart the system.

## Install Three Systemctl Units
To make the python scripts startup automatically at boot, install system services using the following .txt files:
* vfd_systemctl_service.txt
* remote_extras_systemctl_service.txt
* volumio_dial_systemctl_service.txt

Each of these txt files contains commands you must perform to install the systemctl unit.

Example from vfd_systemctl_service.txt:

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> # sudo cp ~/VolumioBoomboxExtras/vfd_systemctl_service.txt /etc/systemd/system/vfd_now_playing.service   
 # sudo chmod 644 /etc/systemd/system/vfd_now_playing.service  
 # sudo systemctl daemon-reload  
 # sudo systemctl enable vfd_now_playing  
 # sudo systemctl restart vfd_now_playing  
</code></pre>
