![board pics](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/BLE/JDY-10/jdy_10_front_back.png)

## List of contents
* [Concept](#concept)
* [Dimensions and range](#dimensions-and-range)
* [Wiring](#wiring)
* [LEDs behaviour](#leds-behaviour)
* [How to update](#how-to-update)
* [Issues](#issues)  
* [Additional info](#additional-info)
* [EasyEDA project](#easyeda-project)
* [Parts list](#parts-list)
* [Resources useful for making such boards](#resources-useful-for-making-such-boards)  
* [Sale](#sale)  

## Concept
The board has 2 main parts:
1. Atmega32U4 chip (the same chip found in boards like Arduino Pro Micro, CJMCU Beetle or Malduino). It is responsible for typing keystrokes.
2. JDY-10 BLE module. It makes the communication between Atmega32U4 and mobile application possible.

In the previous designs of this board the antenna was positioned over metal pins like this:  
<img src="https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/BLE/JDY-10/jdy_10_front_back_old.png" width=200 />  
That decreased the range of it so I decided to move the JDY-10 to the back (so the antenna is positioned "outside") which improved the range a lot. It doesn't look as compact and nice as before but the functionality is priority in this case.    



## Dimensions and range
**PCB:** 14x22.5mm  
**Whole device:** 14x46mm    
**Range:** Up to 14 meters in an open field.   

## Wiring
Full schematic is available at the [EasyEDA project page](https://easyeda.com/michalmonday17/supremeduck_jdy-10). The wiring is equivalent to:  
 
![wiring_image](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/BLE/JDY-10/supremeDuck_JDY-10_bb.png)

# LEDs behaviour
The **blue** LED shows connection status of the JDY-10 module. (LED on = connected with app, LED off - not connected).  

The **green** LED is the "builtin led" of Atmega32U4 and lights up for 100ms whenever message was received from the mobile application (e.g. creating constant light effect when mouse is being moved). It also flashes once when plugged in.    

![plug in gif](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/BLE/JDY-10/plug_in.gif)

## How to update
https://github.com/michalmonday/supremeDuck/wiki/How-to-update

## Issues  
#### Works only with Bluetooth 4.0
It doesn't work with Bluetooth 4.2. Make sure to check specification of your phone if you consider using it.  

#### Lack of pairing password
I've had problem setting the password for pairing, for that reason it is not protected by password/pin. There is option to change the password through application which will activate the password authentication (disabled by default), you can try it yourself, if it works - it works, if it doesn't and you can't connect anymore with the module then it is necessary to use AT command (AT+ISCEN0) to disable password authentication. To input that command do the following:  
-flip the switch towards "Prog" side and plug-in device  
-open Arduino IDE and pick "Tools->Serial Monitor"  
-in the right-bottom corner pick "115200" and "No line ending"  
-type "AT+ISCEN0" into the textbox near the top of the window and press enter  
> If "OK" appears in the main serial monitor white field then it's all good  

Let me know on discord (michalmonday#3687) in case of troubles and we'll most likely fix it.

## Additional info
JDY-08 module does not expect \r\n (carriage return and new line bytes) at the end of AT commands.  
JDY-10 does expect \r\n.  
(It means that "No line ending" option has to be picked in serial monitor for JDY-08 and "Both NL & CR" option has to be picked for JDY-10)  
The default baud rate of both modules is 115200 which is perfect for "Serial1" (RX,TX) of Arduino Pro Micro.  

The MO, MI and SCK pins can be used as I/O pins on Arduino Pro Micro  
MO = pin 16 of Arduino Pro Micro  
MI = pin 14  
SCK = pin 15  

## EasyEDA project
https://easyeda.com/michalmonday17/supremeduck_jdy-10  
![image easyeda design](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/BLE/easyeda_design.png)

## Parts list  
All parts are 0603.  
- [PCB](https://easyeda.com/michalmonday17/supremeduck_jdy-10)  
> I recommend using [OSH Park](https://oshpark.com/), for around $3 (including shipping) it is possible to get 3 PCB copies.    
- [JDY-10](https://www.aliexpress.com/item/1pcs-JDY-10-BLE-Bluetooth-4-0-Uart-Transparent-Transmission-Attachment-Compatible-with-CC2541-Bluetooth-Module/32883118874.html)  
- Atmega32U4-MU [1x](https://www.aliexpress.com/item/ATMEGA32U4-MU-QFN-Original-IC/32878320931.html), [5x](https://www.aliexpress.com/item/Original-10PCS-LOT-ATMEGA32U4-MUR-ATMEGA32U4-MU-MEGA32U4-MU-MEGA32U4-IC-MCU-8BIT-32KB-FLASH-44QFN/32904401092.html) 
> It is the most expensive of the parts, you could as well buy [CJMCU Beetle](https://www.aliexpress.com/item/Pro-Micro-Beetle-Keyboard-BadUSB-USB-ATMEGA32U4-Mini-Development-Expansion-Board-Module-16Mhz-DC-5V-For/32673752547.html) and desolder the chip, this way you'd also get some LEDs, 22-Ohm resistors, 1M resistor and oscillator.    
- [Zener diodes](https://www.aliexpress.com/item/SOD-523-0603-Zener-diode-2V4-2V7-3V0-3V3-3V6-3V9-4V3-4V7-5V1-5V6-6V2/32860182145.html) (2x 3.6V 0.15W MM5Z3V6)  
- [Resistors](https://www.aliexpress.com/item/100pcs-0603-SMD-1-8W-chip-resistor-resistors-0-ohm-10M-0R-1K-4-7K-4K7/32847135098.html) 
    - 2x 22-Ohm (for USB data lines)  
    - 3x 2k-Ohm (for LEDs and voltage divider)  
    - 1x 4.7k-Ohm (for voltage divider)  
    - 1x 1M-Ohm (for Oscillator)   
- [Capacitors](https://www.aliexpress.com/item/100pcs-1PF-10UF-0603-SMD-50V-X7R-10-100nf-104K-4-7UF-1UF-10UF-2-2UF/32883367230.html)  
    - 2x 1uF  
    - 1x 0.1uf(100nF)   
- [Oscillator](https://www.aliexpress.com/item/10PCS-16MHZ-CSTCE16M0V53-3-2-1-3-crystal/32451311354.html) (16MHZ CSTCE16M0V53-R0 3.2*1.3 SMD Crystal)  
- [USB 2.0 Male connector](https://www.aliexpress.com/item/Free-shipping-50pcs-lot-USB-2-0-AM-connector-4pin-USB-jack-180degree-Sink-SMT/1923995230.html) (it has to go deep just as the one from the link)   
- [LEDs](https://www.aliexpress.com/item/5-Colors-x20-Pcs-100pcs-SMD-0603-LED-DIY-Kit-Super-Bright-Red-Green-Blue-Yellow/32888575577.html) (green - Atmega32U4 LED_BUILTIN, blue - JDY_10 connection status)  
- toothpick (for placing solder paste on the PCB)  

## Resources useful for making such boards  
https://github.com/michalmonday/supremeDuck/wiki/Resources-useful-for-making-PCBs

## Sale 
My website - http://monday.pythonanywhere.com/  
Tindie - https://www.tindie.com/products/michalmonday/ble-badusb-jdy-10/  