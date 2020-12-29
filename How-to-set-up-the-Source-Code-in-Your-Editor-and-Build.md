## Preface
1. I use Arch Linux. I'm going to make this tutorial for Linux directories and applications. Java will work cross-platform, so no need to worry about re-writing anything; but file locations will be different. For me `~/Documents/Code/Thisway` would be `C:\Users\<username>\Documents\Code` on Windows. If you're on MacOS for development, 1. I'm so sorry, and 2. Linux and MacOS file locations are near-identical, do some guesswork! Windows users, your guesswork is harder but by now you should know.
2. The IDE I use is Eclipse. Please tweak these instructions for your IDE if you use something different, i.e: IntelliJ.

## Cloning
Use your favourite tool to clone this repo.:
#### Git:
```
git clone https://github.com/Toydotgame/Thisway
```
#### GitHub CLI:
```
gh repo clone Toydotgame/Thisway
```

## Setting up the Project in Your IDE
* Open Eclipse (Again, or your IDE. I'm using Eclipse, that's what I'm going to say.
* Right-click in the navigation pane and select _Import_, you'll get this screen:
![Eclipse Import Menu](https://imgur.com/n1g1m7I.png)
* Select _Projects from Folder or Archive_.
* Press _Next_.
* Select the folder you just cloned:
![File Import Menu](https://imgur.com/CM1I1JG.png)
* Press _Open_.
![Eclipse Import Menu with Files Imported](https://imgur.com/bbPGJal.png)
* Press _Finish_.

## Importing the SDK (Spigot 1.6.4)
* Download `server.jar` from the root of this repo.
### Setting up the library in Eclipse:
* Right-click on your project and select _Properties_ (At the bottom!).
* In the left pane, select _Java Build Path_:
![Eclipse Libraries Window](https://imgur.com/Nzv9Quu.png)
* Go over to the _Libraries_ tab.
* Select _Modulepath_:
![https://imgur.com/yxhY1N6.png](https://imgur.com/yxhY1N6.png)
* Press _Add External JARs_ (on the right).
* Browse to the location where you saved `server.jar` and open it.
* Select _Apply and Close_:
![https://imgur.com/8wR27xw.png](https://imgur.com/8wR27xw.png)

### Open `src/io.github.Toydotgame` in the navigation pane.
### Open `Thisway.java`. That's your source code, ready for you to edit!

## Building a Plugin JAR
Make sure to save before compiling! (`Ctrl`+`S`)
* Right click the _Thisway_ project and select _Export_.
* Select _JAR File_. **Do not** select _Runnable JAR file_, it won't run in Spigot!
![Eclipse Compile Window](https://imgur.com/fW8ipxh.png)
* Press _Next_.
* Tick the box next to the project name (_Thisway_), then deselect all files in the right pane _except_ `plugin.yml` - leave that checked.
![Files to Select](https://imgur.com/QdaB6NJ.png)
* Choose an export location. It's best to choose the `/plugins` folder of your Minecraft Server (For me it would be something like `/home/matthew/ICCMC/plugins`
* Select _Finish_.

## Loading the plugin in your server:
If your server is already running, type `reload` into the console to reload all plugins.
If your server is not already running, launch it, and the plugin will be loaded automatically.