To use this board with other projects it is required to upload the sketch below to it:

```cpp
int program_pin = 2 // 2 of Arduino Pro Micro, SDA, PD1 (19 of Atmega32u4)
int enable_pin = 20 // 20 of Arduino Pro Micro, A2, PF5 (38 of Atmega32u4)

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