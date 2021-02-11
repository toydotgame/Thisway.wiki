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
* Go to the `lib/` folder in the repo. and select `spigot.jar` from that list.
* Select _Apply and Close_:
![https://imgur.com/8wR27xw.png](https://imgur.com/8wR27xw.png)
Rinse and repeat for [SpigotResourcesAPI](https://github.com/robertlit/SpigotResourcesAPI)!

### Open `src/io.github.Toydotgame` in the navigation pane.
### Open `Thisway.java`. That's your source code, ready for you to edit!

## Building a Plugin JAR
### Setting up Ant
Thisway uses Ant mainly for API and other JARs in it's code. Ant also has a feature to auto-build on file saves, nice!
So, to start you'll need to create a `build.ant` file to tell the Ant compiler what to do instead of manually doing this with JDK's compiler in Eclipse or your preferred IDE. (`build.ant` needs to be in the root of the repository)
In `build.ant`, paste the following XML:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project name="SimpleProject" default="CreateJar" basedir = ".">
	<basename file="${basedir}" property="project.projectname"/>
	<property name="project.pluginsLocation" location="/path/to/your/export/location"/>
	
	<target name="clean" description="Cleans project">
		<delete file="${project.pluginsLocation}/${project.projectname}.jar"/>
	</target>
	<target name="CreateJar" description="Create a jar for the project" depends="clean">
		<jar destfile="${project.pluginsLocation}/${project.projectname}.jar">
			<zipfileset src="${basedir}/lib/SpigotResourcesAPI-1.2.jar" includes="**/*.java **/*.class" />
 			<zipfileset src="${basedir}/lib/gson-2.8.6.jar" includes="**/*.java **/*.class" />
			 <fileset dir="${basedir}">
				<include name="**.yml"/> <!-- This is where you can add other filetypes, in this <fileset> tag. Currently it's just `.yml`. -->
			</fileset>
			<fileset dir="${basedir}\bin">
				<include name="**"/>
			</fileset>
		</jar>
	</target>
</project>
```
All you'll need to change here is the `location` attribute of the `<property>` tag on line 4. Change `/path/to/your/export/location/` to wherever you want to export the JAR (Keep in mid that this is a folder, and not a JAR filename). e.g: `C:\Users\H4X0R\Code\Thatway\builds` or `/foo/bar/minecraft_server/plugins`, etc, etc.
Now, right-click your project; click _Properties_; then choose _Builders_ in the left pane. Press _New_ (on the right); select _Ant Builder_; then press _OK_: (Make sure Ant is checked)
![https://imgur.com/T8HcdXT.png](https://imgur.com/T8HcdXT.png)
Select Ant, click _Edit_ on the right, then go to the _Refresh_ tab.
Check _Refresh resources upon completion._ and select the _The project containing the selected resource_ radio button:
![https://imgur.com/Yuvu2eQ.png](https://imgur.com/Yuvu2eQ.png)
Go to the _Targets_ tab; select _Set Targets..._ next to _After a "Clean":_, and make sure the option that starts with `CreateJar` is checked. Press _OK_ to close that window.
#### (Optional) Auto-building
Select the _Set Targets..._ button next to _Auto Build:_, and check the box next to the `CreateJar`-related entry.
That's just about it! Press _OK_ to close the Ant properties window; then press _Apply and Close_ to close the properties window for your project. Whenever you save a file, Ant will build it.
<br>
If you have auto-building on, you're done!
If not, right click `build.ant` in the Package Explorer pane, right-click it, and select _Run As_ - then choose _1 Ant Build_.

## Loading the plugin in your server:
If your server is already running, type `reload` into the console to reload all plugins.
If your server is not already running, launch it, and the plugin will be loaded automatically.