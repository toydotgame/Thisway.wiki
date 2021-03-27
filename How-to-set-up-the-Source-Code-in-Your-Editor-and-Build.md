## Preface
I use Linux and Eclipse. You might use the Mac OS, or Windows; obviously, you'll have to adjust my instructions for the file paths you use on your OS - as well as knowing how to do the things I do in Eclipse _in your IDE_ (where it be IntelliJ or whatever).

## Cloning
#### Over HTTP/HTTPS
```
git clone https://github.com/toydotgame/Thisway.git
```
#### Using SSH
```
git clone git@github.com:toydotgame/Thisway.git
```

## Setting up the Project in Your IDE
* Open your IDE. These instructions will be exactly for Eclipse; other IDEs shouldn't be _too_ different.
* Right-click in the navigation pane and select _Import_.
* Select _Projects from Folder or Archive_.
* Press _Next_.
* Select the folder you just cloned.
* Press _Open_.
* Press _Finish_.

## Importing the SDK (Spigot 1.6.4)
`spigot.jar` is in the `lib/` directory of this repo.
### Setting up the library in Eclipse:
* Right-click on your project and select _Properties_ (At the bottom!).
* In the left pane, select _Java Build Path_.
* Go over to the _Libraries_ tab.
* Select _Modulepath_:<br>
![https://imgur.com/yxhY1N6.png](https://imgur.com/yxhY1N6.png)
* Press _Add JARS_ (on the right).
* Go to the `lib/` folder in the repo. and select `spigot.jar` from that list.
* Select _Apply and Close_.
* Open `src/io.github.toydotgame` in the navigation pane.
* Open `Thisway.java`. That's your source code, ready for you to edit!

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
		    <!-- <zipfileset src="${basedir}/lib/<API>.jar" includes="**/*.java **/*.class" /> -->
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
All you'll need to change here is the `location` attribute of the `<property>` tag on line 4. Change `/path/to/your/export/location/` to wherever you want to export the JAR (Keep in mid that this is a folder, and not a JAR filename). e.g: `C:\Users\H4X0R\Code\Thatway\builds` or `/home/foo/minecraft_server/plugins`, etc.
* Now, right-click your project; click _Properties_; then choose _Builders_ in the left pane. Press _New_ (on the right); select _Ant Builder_; then press _OK_: (Make sure Ant is checked)<br>
![https://imgur.com/T8HcdXT.png](https://imgur.com/T8HcdXT.png)<br>
* Select Ant, click _Edit_ on the right, then go to the _Refresh_ tab.
* Check _Refresh resources upon completion._ and select the _The project containing the selected resource_ radio button:<br>
![https://imgur.com/Yuvu2eQ.png](https://imgur.com/Yuvu2eQ.png)<br>
* Go to the _Targets_ tab; select _Set Targets..._ next to _After a "Clean":_, and make sure the option that starts with `CreateJar` is checked. Press _OK_ to close that window.

#### (Optional) Auto-building
* Select the _Set Targets..._ button next to _Auto Build:_, and check the box next to the `CreateJar`-related entry.
* That's just about it! Press _OK_ to close the Ant properties window; then press _Apply and Close_ to close the properties window for your project. Whenever you save a file, Ant will build it.
<br>

* If you have auto-building on, you're done!
* If not, right click `build.ant` in the Package Explorer pane, right-click it, and select _Run As_ - then choose _1 Ant Build_.

## Loading the plugin in your server:
* If your server is already running, type `reload` into the console to reload all plugins.
* If your server is not already running, launch it, and the plugin will be loaded automatically.