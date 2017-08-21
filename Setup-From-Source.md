Here is a breakdown on how to setup a PopT Star Sensor bridge on a Raspberry PI Zero Wireless or a Raspberry PI 3.  This is NOT the recommended method for those new to Linux.  If you are just starting out, please see the other Wiki page with instructions on setting up from an "image file" <todo: add link>.

First, start with the [Rasbian Lite Image File from raspberrypi.org:](https://www.raspberrypi.org/downloads/raspbian/)  

Extract and write this image file to the SD Card using your tool of choice.  I personally use the "USB Image Writer" program available with Linux Mint.

Note: Use a good quality and fast (class 10/X or higher) SD card!  Recommendation is Sandisk, Samsung, or other approved SD cards. 

After writing the image, insert the micro SD card into the PI Zero W and connect it to a monitor, keyboard, and then power. Boot to the Raspberry PI Zero W.

# Basic Setup of the Raspberry PI Zero W:

    sudo raspi-config

run sudo raspi-config and setup:
* password
* hostname
* Localisation Options:
  * Locale (choose yours and remove the default)
  * TimeZone
  * Keyboard Layout
  * Wi-fi Country
* Interface Options
  * ssh = yes
  * I2C = yes
  * Serial = yes (login over serial = no, serial port hardware enabled = yes)

Setup Wifi to connect to your wireless network

    sudo iwlist wlan0 scan | less

Find available wifi networks

    sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
 
Edit the wpa_supplicant file to add your networking info and add to the bottom:
    
    network={
      ssid="Your network SSID"
      psk="your network psk"
    }
    

ctrl+o to save
ctrl+x to exit
sudo reboot

    ping www.google.com

ping something from the command line to ensure that your wireless is properly connected.

    sudo raspi-config
    sudo apt-get update
    sudo apt-get ugprade

Run the raspi-config again and this time choose the "Update" option to update the Raspberry PI Zero Wireless to the latest firmware.  Then, run the package update and package upgrade commands to update any other install packages.

Install package dependencies:

    sudo apt-get install build-essential libc6-dev libncurses5-dev libncursesw5-dev libreadline6-dev
    sudo apt-get install libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev 
    sudo apt-get install libexpat1-dev liblzma-dev zlib1g-dev openssl
    sudo apt-get install python3.5 i2c-tools 
    sudo apt-get install python3-pip
    sudo apt-get install python3-flask python3-flask-restful python3-flaskext.wtf
    sudo apt-get install python3-psutil

    
Install packages needed with pip:

    sudo pip3 install -U pip
    sudo pip3 install -U setuptools
    sudo pip3 install -U smbus2
    sudo pip3 install -U json2html
    
    








