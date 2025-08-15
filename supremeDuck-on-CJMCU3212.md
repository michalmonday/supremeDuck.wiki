![Back-CJMCU-3212](https://github.com/user-attachments/assets/3f2aa927-4c4e-4fc9-b869-831ee306240a)

CJMCU3212 is a board that contains Atmega32u4 and ESP12F modules (together with a SD card reader module).

It wasn't created with supremeDuck in mind but with few modifications it can run supremeDuck software well.

Steps:
1. Desolder 1K resistor (located just next to the oscillator). It is indicated by red arrow (on the image it was already desoldered).
2. Connect MISO of Atmega32u4 to GPIO_0 of ESP12F (orange wire on images below)
3. Connect MOSI of Atmega32u4 to Enable  of ESP12F (blue wire on images below)
4. Connect a switch to SCL of Atmega32u4 and GND

<img alt="image" src="https://github.com/user-attachments/assets/e6d878f7-31f4-43b9-b8d1-72279d654cbd" />
<img alt="image" src="https://github.com/user-attachments/assets/6c17f0b5-18d2-45aa-9c0b-a7729d258dc9" />

5. Comment-out 2 lines and uncomment 2 lines in [Definitions.h](https://github.com/michalmonday/supremeDuck/blob/master/source/supremeDuck/Definitions.h) file.

Before:
```cpp
#define WIFI_DUCKY_GPIO_0_CONTROL_PIN 2           // 2 of Arduino Pro Micro, SDA, PD1 (19 of Atmega32u4)
#define WIFI_DUCKY_ENABLE_CONTROL_PIN 20          // 20 of Arduino Pro Micro, A2, PF5 (38 of Atmega32u4)

// CJMCU3212 setup
//#define WIFI_DUCKY_GPIO_0_CONTROL_PIN 14           // 14 of Arduino Pro Micro, MISO, PB3 (11 of Atmega32u4)
//#define WIFI_DUCKY_ENABLE_CONTROL_PIN 16          // 16 of Arduino Pro Micro, MOSI, PB2 (10 of Atmega32u4)
```

After:
```cpp
//#define WIFI_DUCKY_GPIO_0_CONTROL_PIN 2           // 2 of Arduino Pro Micro, SDA, PD1 (19 of Atmega32u4)
//#define WIFI_DUCKY_ENABLE_CONTROL_PIN 20          // 20 of Arduino Pro Micro, A2, PF5 (38 of Atmega32u4)

// CJMCU3212 setup
#define WIFI_DUCKY_GPIO_0_CONTROL_PIN 14           // 14 of Arduino Pro Micro, MISO, PB3 (11 of Atmega32u4)
#define WIFI_DUCKY_ENABLE_CONTROL_PIN 16          // 16 of Arduino Pro Micro, MOSI, PB2 (10 of Atmega32u4)
```


Then the software can be flashed by following steps from 2 to 6 in the following guide:
https://github.com/michalmonday/supremeDuck/wiki/How-to-make-wifi-based-version-(Esp8266)



Resources I found useful:  
<img alt="image" src="https://github.com/user-attachments/assets/ce43f91d-571e-4b14-b78a-cd83f75459b2" />
<img alt="image" src="https://github.com/user-attachments/assets/205e20e4-f083-484f-9dd4-80317bb18b9b" />
<img alt="image" src="https://github.com/user-attachments/assets/8748579d-d63d-4c97-b2e4-428b0822ca7d" />

CJMCU3212 schematic:  
<img alt="image" src="https://github.com/user-attachments/assets/34cebdca-5390-4103-96c0-05c54aa21577" />

Wifi-based supremeDuck wiring:  
<img alt="wifi_supremeDuck_with_switch_bb" src="https://github.com/user-attachments/assets/f71e5115-60a3-47d9-9e85-c9eae1dc83a5" />

https://github.com/michalmonday/supremeDuck/wiki/Esp-12F-based-board-documentation

