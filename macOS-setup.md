When I tested it on macOS 10.12 the popup appeared just after plugging-in the device.  

![press key instruction image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/press_key_instruction.png)   

It required me to press the backslash (\\) key which I did using "Plain text" category. Before doing that I had to set the encoding to "UK - gb" because that was the language setting on this Mac.  

<img src="https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/plain_text_backslash.png" height="500">  

After that another popup appeared where I picked **ISO (European)**  

![keyboard type image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/keyboard_type.png)

Additionally, it was necessary to untick the "Use smart quotes and dashes" in the "Keyboard -> Text" menu that can be accessed by clicking on the language flag on the macOS "Start menu" and clicking "Open Keyboard Preferences". That is necessary because otherwise it would type "curly/smart" quotes (not working well with bash) instead of straight ones.  

![disable smart quotes image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/disable_smart_quotes.png)  

I noticed that the "UK - gb" encoding worked alright (not perfect) with "**British - PC**" macOS setting, but worked bad when "British" (without " - PC") was picked. The "US" encoding of supremeDuck worked well with the "**U.S.**" setting of the Mac.  
![working settings image](https://raw.githubusercontent.com/michalmonday/supremeDuck/master/resources/repository%20stuff/macOS_setup/working_settings.png)  

US encoding appears to type all characters well.  
UK - gb encoding types few incorrectly e.g. backslash, for that reason **"Set wallpaper" doesn't work with it**...  
[More info about it](https://apple.stackexchange.com/questions/108269/how-can-i-configure-os-x-mavericks-to-use-a-uk-pc-keyboard-layout)  
[Potential but not tested solution](http://liyang.hu/osx-british.xhtml)  