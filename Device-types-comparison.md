![image](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/PCBs/boards_comparison_2.jpg)   

From left:   
1. [JDY-10 based board](https://github.com/michalmonday/supremeDuck/wiki/JDY_10-based-board-documentation) (BLE)  (old version, the new one has antenna positioned "outside") 
2. [JDY-08 based board](https://github.com/michalmonday/supremeDuck/wiki/JDY_08-based-board-documentation) (BLE)  
3. HC-06 version with case (Bluetooth)  
4. HC-06 version without case (Bluetooth)  
5. [Esp-12F based board](https://github.com/michalmonday/supremeDuck/wiki/Esp-12F-based-board-documentation) (Wifi)  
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
:zap: Lack of pairing password.   

### Differences between JDY-08 and JDY-10 based devices
JDY-10 based device has better range (:heavy_check_mark: around 14 meters in the open field) as compared to JDY-08 based one (:zap: around 5 meters). JDY-10 based board is thinner and longer than JDY-08. JDY-10 version doesn't have a switch like JDY-08 version (that can be used to send AT commands conveniently, but it's just an additional feature, not required for operation of supremeDuck in any way).  

# Bluetooth
:heavy_check_mark: Easy updating (Arduino code only + mobile app), bluetooth module firmware is untouched.   
:zap: Lack of boards/devices that would actually look neat.  
