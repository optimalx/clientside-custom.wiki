# Welcome to the wiki.
Basically the FAQ.
## Why are some weapon models shiny and others not?
The shininess of the weapon models are due to a lighting enhancement, [called ```$phong```](https://developer.valvesoftware.com/wiki/Phong_materials). The ```.vmt``` files are material files that contain properties for the texture, and you can open these files with your favorite text editor. In short, if the file contains ```$phong 1``` or anything related, just delete the lines and the shininess will disappear.

## Where is the M24's viewmodel scope?
I made it black. If you want it removed, [here's the addon](https://steamcommunity.com/sharedfiles/filedetails/?id=128091208).

## Why are some of my guns' viewmodels flipped?
I have no idea. If you know, let me know so I can fix it.

