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
# Technical Details
![System Overview](https://github.com/muniza/kinematic_lute/blob/master/system.jpg)

The system consists of two large parts: Remote and Base Station. 
## Remote
The remote is made of PLA and 3d printed on a makerbot. It was designed to house a 1Ah 2 cell lipo battery, a lightly sanded acrlic rod for lighting effects, a SPST switch, a 5v voltage regulator, three push buttons, a single neopixel led, an atmega32u4 development board, and a wireless module designed for that development board. The microcontroller powers on when the switch is set to the on position. It runs code that sets the light to white and waits for a button press. When a button is pressed, it triggers an interrupt that then checks which pin is high and sends that data over a wireless link to the base station. Details can be found below:
* BOM
* Code for Wireless TX

## Base Station
The base station is made from ABS and 3d printed on a dimension elite 3d printer in six different pieces and molded together by melting acetone and sanding/painting the interface. It was designed to house a 2.2Ah 2 cell lipo battery, 53 lightly sanded acrylic rods for lighting effects, 53 neopixel leds, a SPST switch, four 5v regulators, two atmega32u4 development boards, a wireless module for the atmega32u4, a beaglebone black development board, a custom-made usb audio codec, a 3.1W audio amplifier, and 2W RMS speakers. When the switch is activated, it powers on the wireless microcontroller that checks for signals on the link caused by button presses on the remote. When a signal is caught, it sets three pins high/low. The microcontroller that controls the lights checks its pins for high/low and runs a light sequence that corresponds to the music that will be played. At the same time, the beaglebone black runs a startup script that checks its pins for high/low and plays music depending on the pins' signals. This way, when a button is pressed, there is both lights and sound. The atmega32u4 that controls the lights is programmed through the Arduino IDE because Adafruit wrote a nice library that makes controlling the LED's very easy. Details on parts used and microcontroller code can be found below:
* BOM
* Code for Light Microcontroller
* Code for Wireless RX

### Beaglebone Black Setup


## Problems and Solutions
The automatic gain control on the TPA2017D2 amplifier requires some "warm-up" time before it can reach the peak volume. It is recommended to play a few sounds before the performance. 

Although we had a charging port for the base station, it was covered up by paint so could not be used. It is recommened to have a charging port as the base station draws about 1.3 Amps when all the lights are on so can readily drain batteries.  

The remote is set to only send one packet for every button pressed. If the packet misses due to a noisy area or being out of range, then the lights and sound will not activate. During the show this caused many problems because the actor would press the button a number of times but the base station never received anything due to the large amount of noise in the room. A way to fix this is to set a flag for acknowledgement of a button press. This requires us to set the link as full duplex instead of simplex so that if a packet misses, the remote will continue to send the same data until the base station receives it and sends back an acknowledgment.