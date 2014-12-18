***
# About
The kinematic lute is a project part of the Orpheus and Eurydice: Electromechanical Redux show at the Slought Foundation in Philadelphia. More info on the show can be found [here](https://slought.org/resources/orpheus_and_eurydice). The show was the final project for MEAM516 - Advanced Mechatronics in Reactive Spaces - taught by Professor Mark Yim. Basically, it makes sound and lights in response to button presses on a remote.

### Team Members:
* [Alfredo Muniz](https://github.com/muniza)
* [Sade Oba](http://www.sadeoba.com/)
* [Nicholas LaBarbera](https://github.com/nlab)
* Nino Amazzurco
* Eunil Kim

***
# Gallery

Video Demonstration (Click Image):

<a href="http://www.youtube.com/watch?feature=player_embedded&v=C4zP0aUcJtM
" target="_blank"><img src="http://img.youtube.com/vi/C4zP0aUcJtM/0.jpg" 
alt="Click for Video" width="720" height="540" border="10" /></a>

In the Dark:![Dark](https://github.com/muniza/kinematic_lute/blob/master/images/base_dark.jpg)

In the Light:![Light](https://github.com/muniza/kinematic_lute/blob/master/images/base_light.jpg)

Architect's Vision:![side view](https://github.com/muniza/kinematic_lute/blob/master/images/base_start.png)

Architect's Rendering:![side view](https://github.com/muniza/kinematic_lute/blob/master/images/base_architect.png)

Side View Rendering:![side view](https://github.com/muniza/kinematic_lute/blob/master/images/base_side.png)

Top View Rendering:![side view](https://github.com/muniza/kinematic_lute/blob/master/images/base_top.png)

Side View Cross Section:![side view](https://github.com/muniza/kinematic_lute/blob/master/images/base_open.png)

***
# Technical Details
![System Overview](https://github.com/muniza/kinematic_lute/blob/master/images/system.jpg)

The system consists of two large parts: Remote and Base Station. 
## Remote
The remote is made of PLA and 3d printed on a makerbot. It was designed to house a 1Ah 2 cell lipo battery, a lightly sanded acrlic rod for lighting effects, a SPST switch, a 5v voltage regulator, three push buttons, a single neopixel led, an atmega32u4 development board, and a wireless module designed for that development board. The microcontroller powers on when the switch is set to the on position. It runs code that sets the light to white and waits for a button press. When a button is pressed, it triggers an interrupt that then checks which pin is high and sends that data over a wireless link to the base station. Details can be found below:
* [BOM for Remote](https://github.com/muniza/kinematic_lute/blob/master/schematics/bom_remote.csv)
* [Code for Wireless TX](https://github.com/muniza/kinematic_lute/blob/master/tx/main.c)
* [Mechanical Design Files](https://github.com/muniza/kinematic_lute/blob/master/mechanical/Lute_Handheld2.zip?raw=true)
* [Electrical Schematic](https://raw.githubusercontent.com/muniza/kinematic_lute/master/schematics/remote.sch)

Remote electrical schematic is below:
![Remote Schematic](https://github.com/muniza/kinematic_lute/blob/master/images/remote_schematic.png)

## Base Station
The base station is made from ABS and 3d printed on a dimension elite 3d printer in six different pieces and molded together by melting acetone and sanding/painting the interface. It was designed to house a 2.2Ah 2 cell lipo battery, 53 lightly sanded acrylic rods for lighting effects, 53 neopixel leds, a SPST switch, four 5v regulators, two atmega32u4 development boards, a wireless module for the atmega32u4, a beaglebone black development board, a [custom-made usb audio codec](https://github.com/surveycorps/e_apro/tree/master/audio), a 3.1W audio amplifier, and 2W RMS speakers. When the switch is activated, it powers on the wireless microcontroller that checks for signals on the link caused by button presses on the remote. When a signal is caught, it sets three pins high/low. The microcontroller that controls the lights checks its pins for high/low and runs a light sequence that corresponds to the music that will be played. At the same time, the beaglebone black runs a startup script that checks its pins for high/low and plays music depending on the pins' signals. This way, when a button is pressed, there is both lights and sound. The atmega32u4 that controls the lights is programmed through the Arduino IDE because Adafruit wrote a nice library that makes controlling the LED's very easy. Details on parts used and microcontroller code can be found below:
* [BOM for Base Station](https://github.com/muniza/kinematic_lute/blob/master/schematics/bom_base.csv)
* [Code for Light Microcontroller](https://github.com/muniza/kinematic_lute/blob/master/lights/lute_lightshow.ino)
* [Code for Wireless RX](https://github.com/muniza/kinematic_lute/blob/master/rx/main.c)
* [Mechanical Design Files](https://github.com/muniza/kinematic_lute/blob/master/mechanical/Lute_Assem1.zip?raw=true)
* [Electrical Schematic](https://raw.githubusercontent.com/muniza/kinematic_lute/master/schematics/base_station.sch)

Base Station Schematic is below:
![Base Station Schematic](https://github.com/muniza/kinematic_lute/blob/master/images/base_schematic.png)

### Programming the Microcontrollers
The atmega32u4 can be programmed by flashing hex files to it. We first need to install a few packages: `sudo apt-get install gcc-avr avrdude avr-libc dfu-programmer`. We can then cd to the kinematic_lute directory and run `make`. Then we can connect the board and put it into bootloader mode and run `sudo make flash` to put the hex file on the atmega32u4. This works for the tx and the rx. The microcontroller that handles the lights works a little differently. We are running the arduino ide which can be installed by `sudo apt-get install arduino-core`. Then we can get the adafruit neopixel library `git clone https://github.com/adafruit/Adafruit_NeoPixel` and add the library to our arduino library path. Then we can setup the arduino program to show us where the hex file is being produced by checking the `file->preferences->show verbose output during compilation`. We can then open the light.ino file and compile it. We should see a location `/tmp/build8192839214***/light.cpp.hex`. We can cd to that directory and run `sudo dfu-programmer atmega32u4 erase` and then `sudo dfu-programmer atmega32u4 flash light.cpp.hex`.

### Beaglebone Black Setup
We used the beaglebone black revision C. We ran everything off the SD card and not the eMMC so that we can easily modify the files. To always boot off of the SD card, we need to remove the MLO boot file from the eMMC. To do this we first burn an image to the SD card. We used the [latest angstrom image](https://s3.amazonaws.com/angstrom/demo/beaglebone/Angstrom-Cloud9-IDE-GNOME-eglibc-ipk-v2012.12-beaglebone-2013.06.20.img.xz) found on beagleboard website. Once we boot off the SD card, we can make a tmp directory for mounting the eMMC image and then mount it. It should be located at /dev/mmcblk1p1. We just need to mount that to tmp and rename MLO to MLO.old. Then we can unmount it. We can test by restarting the beaglebone and ensuring that it always boots off the sd card and not the eMMC.

Next we need to automatically login so we edit the file 
`/etc/systemd/system/getty.target.wants/serial-getty@ttyO*.service`
and change the line
`ExecStart=-/sbin/getty 115200 %I`
to
`ExecStart=-/sbin/getty -a root 115200 %I`
We can then run `reboot` and it should say we automatically logged in. 

We now need to install the Adafruit BBIO library so that we can easily use interrupts on the beaglebone black. To do this we need internet and the easiest way is internet tethering through the usb cable. We can connect the beaglebone to our computer through a usb and run `ifconfig`. We should see the beaglebone pop up as an ethernet (mine was eth7). We can then setup our internet route `sudo iptables --table nat --append POSTROUTING --out-interface eth0 -j MASQUERADE`. We replace eth0 with our ethernet interface (not the beaglebone one). We can setup forwarding on iptables `sudo iptables --append FORWARD --in-interface eth7 -j ACCEPT`. We replace eth7 with the beaglebone ethernet numeration. Then we can turn on ip forwarding by writing a `1` to `/proc/sys/net/ipv4/ip_forward` in sudo. Then just to be sure we can run `sudo iptables -A POSTROUTING -t nat -j MASQUERADE`. 

On the beaglebone black, we can run `route add default gw 192.168.7.1` and add `nameserver 8.8.8.8` as a newline to `/etc/resolve.conf`. We can then test by `ping google.com`. We should receive packets. 

Now we can install the Adafruit BBIO library by running `/usr/bin/ntpdate -b -s -u pool.ntp.org`. If no errors, then we can install the Adafruit BBIO with `opkg update && opkg install python-pip python-setuptools python-smbus`. Once that clears, we can run `pip install Adafruit_BBIO`. If there are no errors then the install should be working fine. 

We can now setup the startup script to run our python file everytime we startup using a crontab. First we can clone the repository on the beaglebone `git clone https://github.com/muniza/kinematic_lute`. Then we can cd to the kinematic_lute directory and run `crontab -e`. We can then add the lines `@reboot python /home/root/kinematic_lute/launcher.py &`. We can now reset the beaglebone and it should run the script automatically. 

Lastly we need to setup mixing by copying the file `/home/root/kinematic_lute/.asoundrc` to `/home/root/.asoundrc`. This sets up sound to be mixed using the native alsa mixer plugin on the usb audio codec.

## Problems and Solutions
The automatic gain control on the TPA2017D2 amplifier requires some "warm-up" time before it can reach the peak volume. It is recommended to play a few sounds before the performance. 

Although we had a charging port for the base station, it was covered up by paint so could not be used. It is recommened to have a charging port as the base station draws about 1.3 Amps when all the lights are on so can readily drain batteries.  

The remote is set to only send one packet for every button pressed. If the packet misses due to a noisy area or being out of range, then the lights and sound will not activate. During the show this caused many problems because the actor would press the button a number of times but the base station never received anything due to the large amount of noise in the room. A way to fix this is to set a flag for acknowledgement of a button press. This requires us to set the link as full duplex instead of simplex so that if a packet misses, the remote will continue to send the same data until the base station receives it and sends back an acknowledgment.