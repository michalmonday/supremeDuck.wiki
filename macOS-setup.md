When I tested it on macOS 10.12 the popup appeared just after plugging-in the device. It required me to press "\\" key which I did using "Plain text" category. After that the popup required to pick language. I noticed that the "UK - gb" encoding worked well with "British - PC" macOS setting, but worked bad when "British" (without " - PC") was picked. ("U.S." worked well though)  

![british pc image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/british_pc.jpg)  

Additionally, it was necessary to untick the "Use smart quotes and dashes" in the "Keyboard -> Text" menu that can be accessed by clicking on the language flag on the macOS "Start menu" and clicking "Open Keyboard Preferences". That is necessary because otherwise it would type "curly/smart" quotes (not working well with bash) instead of straight ones.  

![open keyboard preferences image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/open_keyboard_preferences.jpg)  

![disable smart quotes image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/disable_smart_quotes.jpg)  