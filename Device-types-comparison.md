![image](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/boards_comparison_2.jpg)   

From left:   
1. JDY-10 based board (BLE)  (old version, the new one has antenna positioned "outside") 
2. JDY-08 based board (BLE)  
3. HC-06 version with case (Bluetooth)  
4. HC-06 version without case (Bluetooth)  
5. Esp-12F based board (Wifi)  
6. Esp-12F + CJMCU-Beetle (Wifi)  

# Wifi
:heavy_check_mark: Able to run other projects like wifi_ducky or ESPloitV2.  
:heavy_check_mark: Range is not bad (around 14 meters in the open field)  
:zap: Occasional lag spikes in mouse movement especially shortly after connecting with access point (it doesn't happen with bluetooth or BLE versions), I'd say it's less reliable than Bluetooth and BLE versions because of that.  
:zap: More complex updating (requires uploading code to Esp by using NodeMCU Flasher).  
:zap: Mobile data has to be disabled on the smartphone, meaning that "Preview" feature and in-built web browser use is not straightforward. The same applies to using ducky script presets hosted on Github.  
> These still can be used but mobile data has to be enabled for that and disabled afterwards.  
![gif](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/Wifi/preview_with_wifi_version.gif)  

# BLE
:heavy_check_mark: Easy updating (Arduino code + mobile app), BLE module firmware stays untouched.  
:heavy_check_mark: The boards are small.  
> JDY-10 based board is smaller than JDY-08 but doesn't have a switch (that can be used to send AT commands conveniently, but it's just an additional feature, not required for operation of supremeDuck in any way).  

:heavy_check_mark: Range of JDY-10 based device is not bad (around 14 meters in the open field) 

:zap: Lack of pairing password.  
:zap: Range of JDY-08 based board is low (around 5 meters)

# Bluetooth
:heavy_check_mark: Easy updating (Arduino code only + mobile app), bluetooth module firmware is untouched.   
:zap: Lack of boards/devices that would actually look neat.  
