### Video
Assembling the parts together:
https://www.youtube.com/watch?v=lb6cKvJvXkY


### Resources to get familiar with:  
- [Tools for Surface Mount Soldering](http://store.curiousinventor.com/guides/Surface_Mount_Soldering/Tools)   
    I use these:  
    - [858D hot air station](https://www.ebay.co.uk/itm/858D-220V-SMD-Soldering-Desoldering-Station-Hot-Air-Rework-Gun-Tool-3-Nozzles/301966004104)  
    - [tweezers](https://www.aliexpress.com/item/3PCS-Metal-Non-magnetic-Stainless-Steel-Anti-static-Tweezers-ESD-Plier-for-Jewelry-ICs-SMD-SMT/32411210235.html)  
    - [flux](https://www.ebay.co.uk/itm/1PCS-YOSKER-951-10ml-Rosin-Flux-Pen-DIY-Solar-Cells-Panels-Electrical-Soldering/272011224292)  
    - [XG-40 BGA soldering paste](https://www.aliexpress.com/item/Free-shipping-5-PCS-lot-of-XG-Z40-10-cc-machine-welding-flux-free-solder-paste/32486343042.html)  
    - [0.3mm tin](https://www.aliexpress.com/item/63-37-2-0-Tin-Lead-Melt-Rosin-Core-Solder-0-3-0-4-5-6/32913089177.html)  

- [GreatScott - From Idea to Schematic to PCB - How to do it easily!](https://www.youtube.com/watch?v=35YuILUlfGs)  
- [GreatScott - EasyEDA - Free Schematic & PCB Design + Simulation Software Review](https://www.youtube.com/watch?v=SpKK6o4ffts)  
- [Seytonic - MalDuino: How It's Made](https://www.youtube.com/watch?v=856D92qWpYo)  
- [SparkFun - Hot Air Rework with David Stillman](https://www.youtube.com/watch?v=9D0oTGeheBA)  
- [SMD soldering practice set](https://www.aliexpress.com/item/CD4017-Rotating-LED-SMD-NE555-Soldering-Practice-Board-DIY-Kit-Fanny-Skill-Training-Electronic-Suit/32812908140.html)  
- [Similar projects schematics](https://github.com/michalmonday/supremeDuck/blob/master/resources/repository%20stuff/PCBs/Wifi/RESOURCES.md) 
> These schematics is what I used when designing the PCB, it is not really needed for quick building of it, but it's useful when trying to modify the design or create new one "from scratch".  


### Parts required:  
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
- USB 2.0 Male connector (depending on preference)  
    - ["G49"](https://www.aliexpress.com/item/10pcs-lot-USB-2-0-4Pin-A-Type-Male-Plug-SMT-Connector-Black-G49-for-Data/32826261577.html) by LOSUYINE  
    - ["USB 2.0-003 sink"](https://www.aliexpress.com/item/10Pcs-High-Quality-USB-2-0-Jack-A-Type-Male-Plug-Connector-USB-jack-180-Degree/32904808079.html) connector from Aliexpress  
    - ["USB-07 C183610"](https://lcsc.com/product-detail/USB-Connectors_USB-07_C183610.html) by SOFNG  
    - alternatively standard "through-hole" connector (that does not get as deep into the board as 3 options above)  
> I ordered few different types of connectors, so once they arrive I'll update which fits best.  
- [LEDs](https://www.aliexpress.com/item/5-Colors-x20-Pcs-100pcs-SMD-0603-LED-DIY-Kit-Super-Bright-Red-Green-Blue-Yellow/32888575577.html) (personally I'm going to use green one as the main LED and most likely yellow for TX and RX leds)  
- toothpick (for placing solder paste on the PCB)  

