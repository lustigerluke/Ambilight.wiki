Raspberry Image Processing
========================

**actual**

 * set up Raspbian Jessie Lite
 * recognize that raspberry will not be able to drive WS2812 LED because it is not captable for realtime GPIO. It may is better to use I2C or faster SPI. Just exprot the distance measured by motion tracking


**write image to sd usung terminal commands** 

* to see the actual mounted drives

		* lsblk
		* mount

* to unmount a device
	* umount <device>
	* umount /dev/sdb1

* to write image to 
	* sudo dd bs=4M if=/dev/zero of=/dev/sdb oflag=sync 
	* sudo dd bs=4M if=/home/lukas/RaspberryProjects/2016-05-27-raspbian-jessie.img of=/dev/sdb oflag=sync

* write backup from sd to disk
	* sudo dd if=/dev/sdb of=~/RaspberryProjects/motion-track/image/jessie.img



**WIFI**

 * sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
network={
        ssid="YourSSID"
        wep_key0="password12345"
}

**enable ssh and camera**

	sudo raspi-config

 * enable camera
 * enable ssh (advanced menue)

**get motion-tracking running**
 
	* sudo apt-get install python-opencv python-picamera
	* mkdir motion-track
	* cd motion-track   
	* wget https://raw.github.com/pageauc/motion-track/master/motion-track.py

	* sudo apt-get install lightdm
	* sudo apt-get install lubuntu-core xvfb x11vnc


**install numpy**
* 

**ambilight**
* sudo apt-get install python-matplotlib

