![switch image prog](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/front_back_new.png)

## List of contents
* [Concept](#concept)
* [Dimensions and range](#dimensions-and-range)
* [Function of the switch](#function-of-the-switch)
* [Wiring](#wiring)
* [LEDs behaviour](#leds-behaviour)
* [Issues](#issues)
* [How to update](#how-to-update)
* [Compability with other projects](#compability-with-other-projects)
* [Additional info](#additional-info)
* [Video of assembling the board](#video-of-assembling-the-board)
* [EasyEDA project](#easyeda-project)
* [Parts list](#parts-list)
* [Resources useful for making such boards](#resources-useful-for-making-such-boards)
* [Sale](#sale) 

## Concept
The board has 2 main parts:
1. Atmega32U4 chip (the same chip found in boards like Arduino Pro Micro, CJMCU Beetle or Malduino). It is responsible for typing keystrokes.
2. Esp-12F wifi module. It makes the communication between Atmega32U4 and mobile application possible.

Essentially it's a board that mimics CJMCU Beetle in [this kind of setup](https://www.youtube.com/watch?v=Utq4C9S3-uI) but is shaped/wired to allow soldering Esp-12F to the back of it. It also has a switch.

## Dimensions and range
**PCB:** 16x28.3mm (1.6mm thickness, I'd pick lower thickness but Esp-12F generates a lot of heat)   
**Whole device length:** 44.7mm  
**Range:** 14 meters  

## Function of the switch
If you are familiar with [wifi_ducky](https://github.com/spacehuhn/wifi_ducky) project you probably know that in order to update the Esp-12F bin file it is required to upload a [separate/special](https://gist.github.com/spacehuhn/b2b7d897550bc07b26da8464fa7f4b36) code to Atmega32U4, meaning that a single update requires 3 actions:  
1. Upload of the separate/special code to Atmega32U4 using Arduino IDE.  
2. Upload of Esp-12F bin file through "Nodemcu flasher".  
3. Upload of the main Arduino code to Atmega32U4.  

The function of the switch is to simplify this process. supremeDuck code already contains the "separate/special" code that is required to flash the Esp-12F, and runs it when the switch is turned into "Prog" position while powering the device. With the switch, update of Esp-12F code looks like this:
1. Switch is set to "Prog" side (when device is unplugged).  
![switch image prog](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/switch_prog.png)
2. Upload of Esp-12F [bin file](https://github.com/michalmonday/supremeDuck/blob/master/source/Esp8266%20version%20stuff/Esp8266.bin) through [NodeMCU Flasher](https://github.com/nodemcu/nodemcu-flasher).  
3. Switch is set back to "Work" side (when device is unplugged).  
![switch image work](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/switch_work.png)

## Wiring
Full schematic is available at the [EasyEDA project page](https://easyeda.com/michalmonday17/supremeduck_wifi). The wiring is equivalent to:  
 
![wiring_image](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/wifi_guide_images/wifi_supremeDuck_with_switch_bb.png)

# LEDs behaviour
The **blue** LED of Esp-12F:  
- lights up for 1 second at the begining of the supremeDuck code (it shows that the esp code is running properly)  
- blinks quickly 3 times when it successfully handshakes with Atmega32U4  
- stays off during normal operation (after 1 sec blink + 3 quick blinks for the handshake)  
> It also blinks once very quickly when esp is powered (regardless whether it's in normal or programming mode) and blinks rapidly when the bin file is being uploaded to it (using NodeMCU Flasher).  

The **green** LED near Atmega32U4:
- lights up for 100ms after handshake with Esp
- lights up for 100ms whenever message was received from the mobile application (e.g. creating constant light effect when mouse is being moved)  

2 **yellow** LEDs (TX and RX) are indicators of Atmega32U4 receiving or transmitting data through serial (USB).
> In the prototypes I ordered from OSH Park these were connected to GND (meaning they are normally turned on), the current design of the board has them connected to VCC (meaning they are normally turned off).

Correct startup preview:  
![startup preview gif](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/LEDs_startup.gif)

## Issues
:zap: Occasional lag spikes in mouse movement especially shortly after connecting with access point.  
> It seems like it's caused by the Esp-12F itself. I also noticed that the supplying source of the Esp-12F really matters. I ordered Esp-12F boards from 3 different sources. The boards from [this source](https://www.aliexpress.com/item/Free-shipping-10pcs-ESP8266-serial-WIFI-wireless-module-wireless-transceiver/2037396994.html) ("Brand Name: AITEXM ROBOT") were acting very slow, making the device very frustrating to use, almost unusable.    
  
:zap: Esp-12F gets quite hot.  
> It doesn't seem to affect its' operation. I intentionally left this board plugged in for few hours just to make sure it doesn't fail over time due to heat.

## How to update
https://github.com/michalmonday/supremeDuck/wiki/How-to-update

## Compability with other projects
To use this board with other projects it is required to upload the sketch below to it:

```cpp
int program_pin = 2 // 2 of Arduino Pro Micro, SDA, PD1 (19 of Atmega32u4) - pin controlling the state of GPIO 0 (Esp-12F pin)
int enable_pin = 20 // 20 of Arduino Pro Micro, A2, PF5 (38 of Atmega32u4) - pin controlling state of "EN" (Esp-12F pin)

void setup()
{
  Serial1.begin(115200);
  Serial.begin(115200);
  pinMode(enable_pin, OUTPUT);
  pinMode(program_pin, OUTPUT);
  digitalWrite(program_pin, LOW);
  digitalWrite(enable_pin,HIGH);
}

void loop()
{
  while(Serial1.available()){
    Serial.write((uint8_t)Serial1.read());
  }

  if(Serial.available()){
    while(Serial.available()){
      Serial1.write((uint8_t)Serial.read());
    }
  }
}
```

That will turn the Esp8266 into programming mode once the board is replugged, so it will be possible to use NodeMcu flasher or esptool just as suggested in wifi_ducky or ESPloitV2.   

You can notice that the code is very similar to the ones used in wifi_ducky for example, but it has pins defined to match the connections on the PCB (where pin 2 controls the GPIO 0 and pin 20 controls the "EN" pin of the Esp, both of them are turning the Esp into programming and working modes).

**Side note:**  
The purpose of the switch on the board is to automatically run the code above without the need to upload it when we want to reflash the Esp, that is implemented in the supremeDuck code. I suggested to use [the same method](https://github.com/spacehuhn/wifi_ducky/issues/96) in wifi_ducky but I don't know if it will be added. You can implement it yourself though, the suggestion includes all the instructions on how to modify the "arduino_wifi_duck.ino" from wifi_ducky project.

## Additional info
The MO, MI and SCK pins can be used as I/O pins on Arduino Pro Micro  
MO = pin 16 of Arduino Pro Micro  
MI = pin 14  
SCK = pin 15  

The switch also can be reprogrammed to do something different, it connects pin 3 of Arduino Pro Micro with GND when it's switched towards "Prog" (it should be used as [INPUT_PULLUP](https://www.arduino.cc/en/Tutorial/DigitalInputPullup)). For example: 
```cpp
pinMode(3, INPUT_PULLUP);
if (digitalRead(3) == LOW ) { 
// switch is on, programming mode
}
else{
// switch is off, working mode
}
```

## Video of assembling the board
https://www.youtube.com/watch?v=lb6cKvJvXkY

See [this](https://github.com/michalmonday/supremeDuck/wiki/Flashing-bootloader-to-Atmega32U4-using-Arduino-IDE) for additional info about flashing bootloader (useful if you're planning to create similar board yourself).  

**Notes:**  
:zap: In the video I placed solder paste on a piece of paper. It is better to put it on a piece of plastic like credit card (because paper soaks the moisture, making the paste dry quicker).  
:zap: At 01:20 of the video I am using hotair station with the board positioned over the table without any heat resistant mat. Doing this will most likely damage the table (which happened to me few times, I treat it as a workbench though).   

It is a good idea to use microscope to check the position of the Atmega32U4 chip before heating it up. Applying the right amount of solder paste, positioning of the chip and getting rid of solder bridges is the biggest challenge when creating these I think. Too much solder paste leads to many solder bridges, not enough solder paste may lead to lack of connection or cold solder joint (which is worse than lack of connection) and in such case it may be necessary to re-solder the pins using normal soldering iron. The images below show how the pins should be positioned, it also shows that £10 microscope can be very useful. It is really difficult to see how pins are aligned with naked eye. The structure of solder paste can be noticed, it consists of small "balls", it's very important to wear gloves when handling it because these "balls" get inside the skin and cause serious, permanent health issues.

<img src="https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/chip_position.jpg" width=300 />

<img src="https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/chip_position_2.jpg" width=300 /> 

## EasyEDA project
https://easyeda.com/michalmonday17/supremeduck_wifi  
![image easyeda design](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/easyeda_design.png)

## Parts list  
All parts are 0603 except zener diodes that are 1206 (I couldn't find smaller ones that would provide as much current).  
- [PCB](https://easyeda.com/michalmonday17/supremeduck_wifi)  
> I recommend using [OSH Park](https://oshpark.com/), for $3.40 (including shipping) they delivered the  3 copies of the first version in 18 days.  
- [Esp-12F](https://www.aliexpress.com/item/Free-shipping-10pcs-ESP8266-serial-WIFI-wireless-module-wireless-transceiver/2037396994.html)  
- Atmega32U4-MU [1x](https://www.aliexpress.com/item/ATMEGA32U4-MU-QFN-Original-IC/32878320931.html), [5x](https://www.aliexpress.com/item/Original-10PCS-LOT-ATMEGA32U4-MUR-ATMEGA32U4-MU-MEGA32U4-MU-MEGA32U4-IC-MCU-8BIT-32KB-FLASH-44QFN/32904401092.html) 
> It is the most expensive of the parts, you could as well buy [CJMCU Beetle](https://www.aliexpress.com/item/Pro-Micro-Beetle-Keyboard-BadUSB-USB-ATMEGA32U4-Mini-Development-Expansion-Board-Module-16Mhz-DC-5V-For/32673752547.html) and desolder the chip, this way you'd also get some LEDs, 22-Ohm resistors, 1M resistor and oscillator.    
- [Zener diodes](https://www.aliexpress.com/item/100PCS-BZT52C3V6-3-6V-W4-SOD123-1206/32962410157.html?spm=a2g0s.9042311.0.0.27424c4dC2BrfB) (2x BZT52C3V6 3.6V 0.5W 1206)  
- [Resistors](https://www.aliexpress.com/item/100pcs-0603-SMD-1-8W-chip-resistor-resistors-0-ohm-10M-0R-1K-4-7K-4K7/32847135098.html) 
    - 2x 22-Ohm (for USB data lines) 
    - 3x 2k-Ohm (for LEDs, I don't like them being too bright but you may choose smaller value especially if you will use some kind of case) 
    - 1x 1M-Ohm (for Oscillator)  
- [Capacitors](https://www.aliexpress.com/item/100pcs-1PF-10UF-0603-SMD-50V-X7R-10-100nf-104K-4-7UF-1UF-10UF-2-2UF/32883367230.html)  
    - 2x 1uF  
    - 1x 0.1uf(100nF)   
- [Mini switch](https://www.aliexpress.com/item/MINI-micro-Slide-Switch-On-OFF-2-Position-1P2T-SPDT-Miniature-Horizontal-Slide-Switch-SMD-7/32655484942.html) (#DSC0011)  
> This switch became hard/expensive to get. I added design with alternative switch that is cheap and common ([MSK-12C02](https://www.aliexpress.com/item/50Pcs-Mini-7-Pin-On-Off-1P2T-SPDT-MSK-12C02-SMD-Toggle-Slide-Switch-For-MP3/32839604589.html))
- [Oscillator](https://www.aliexpress.com/item/10PCS-16MHZ-CSTCE16M0V53-3-2-1-3-crystal/32451311354.html) (16MHZ CSTCE16M0V53-R0 3.2*1.3 SMD Crystal)  
- [USB 2.0 Male connector](https://www.ebay.co.uk/itm/USB-Male-Type-A-2-0-Jack-4-Terminal-90-Degree-PCB-Socket-Connector-White-5pcs/362278521671) (standard "through-hole", "90 degrees")  
- [LEDs](https://www.aliexpress.com/item/5-Colors-x20-Pcs-100pcs-SMD-0603-LED-DIY-Kit-Super-Bright-Red-Green-Blue-Yellow/32888575577.html) (personally I'm going to use green one as the main LED and most likely yellow for TX and RX leds)  
- toothpick (for placing solder paste on the PCB)  

## Resources useful for making such boards  
https://github.com/michalmonday/supremeDuck/wiki/Resources-useful-for-making-PCBs

## Sale
My website - http://prankingdevice.co.uk  
Tindie - https://www.tindie.com/products/michalmonday/wifi-badusb/  