Currently presets can be added/edited/removed through "Manage Presets" category in the mobile app so the steps below are not required. Things to remember:  
- Names cannot contain commas  
- "Youtube" category requires video ID only, not the whole link. For example if the link is: https://www.youtube.com/watch?v=vWaljXUiCaE then only **vWaljXUiCaE** should be input as "Content" of the preset.  
- "Execute command" and "Execute program" categories have the following format of "Content":  
windows_variation,linux_variation,mac_variation  
This way you can add commands/programs differently for other systems.

![image](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/manage_presets/manage_presets_2.png)  
  
  
  
![image_2](https://raw.githubusercontent.com/michalmonday/files/master/supremeDuck/resources/repository%20stuff/manage_presets/manage_presets.png)

**Old way**  
1. Download the [MIT AI2 project](https://github.com/michalmonday/supremeDuck/blob/master/source/supremeDuck.aia).  
2. Go to [app inventor website](http://ai2.appinventor.mit.edu) and register (it's free).  
3. Import the project which was downloaded earlier by using top navigation bar. Click at: "Projects -> Import project (.aia) from my computer"  
4. Click on the newly imported project and click on the "Blocks" button to view the codeblocks of it.  
> The "Blocks" button is located on the right side.  
5. Navigate around the bottom right of the page and find the preset lists.  
> See the video at the end of this guide for the exact location.  
6. Edit presets as you wish, their format is: NAME COMA LINK (example: MY_PRESET,http://mywebsite.com)  
> Keep in mind that the name of the preset cannot include any comas because coma is used to separate the name from link.  
7. To save the project click on "Build" button at the top navigation bar and choose from the 2 options.  
> 1st option (QR code) requires you to have an application on your mobile to scan the code. The 2nd option ("save .apk to my computer") doesn't require it.  

The process described above is presented in [this video](https://youtu.be/MoPB0OIScLo).  

