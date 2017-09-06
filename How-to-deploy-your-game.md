## Launch4j
* [Launch4j Website](http://launch4j.sourceforge.net/)
* [Launch4j Download](https://sourceforge.net/projects/launch4j/)

TODO: Add settings screenshots
### Example Launch4j settings XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<launch4jConfig>
  <dontWrapJar>false</dontWrapJar>
  <headerType>gui</headerType>
  <jar>mylitienginegame-v0.0.1.jar</jar>
  <outfile>mylitienginegame-v0.0.1.exe</outfile>
  <errTitle></errTitle>
  <cmdLine></cmdLine>
  <chdir>.</chdir>
  <priority>normal</priority>
  <downloadUrl>http://java.com/download</downloadUrl>
  <supportUrl></supportUrl>
  <stayAlive>false</stayAlive>
  <restartOnCrash>true</restartOnCrash>
  <manifest></manifest>
  <icon>mylitienginegame.ico</icon>
  <jre>
    <path></path>
    <bundledJre64Bit>false</bundledJre64Bit>
    <bundledJreAsFallback>false</bundledJreAsFallback>
    <minVersion>1.8.0</minVersion>
    <maxVersion></maxVersion>
    <jdkPreference>preferJre</jdkPreference>
    <runtimeBits>64/32</runtimeBits>
  </jre>
  <versionInfo>
    <fileVersion>1.0.0.0</fileVersion>
    <txtFileVersion>1.0.0.0</txtFileVersion>
    <fileDescription>mylitienginegame</fileDescription>
    <copyright>gurkenlabs</copyright>
    <productVersion>0.0.1.0</productVersion>
    <txtProductVersion>v0.0.1-alpha</txtProductVersion>
    <productName>mylitienginegame</productName>
    <companyName>gurkenlabs.de</companyName>
    <internalName>mylitienginegame</internalName>
    <originalFilename>mylitienginegame-v0.0.1.exe</originalFilename>
    <trademarks></trademarks>
    <language>ENGLISH_US</language>
  </versionInfo>
</launch4jConfig>
```
## Create an ant script
### Example Ant script using Launch4j
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<project default="create_run_jar" name="Create Runnable Jar for your LITIengine game">
  <property environment="env"/>

  <property name="dir.buildfile" value="." />

  <property name="dir.litienginebuildfile" value="${env.LITIENGINE_DIR}" />
  <property name="dir.jar" value="dist" />
  <property name="launch4j.dir" location="${env.LAUNCH4J_DIR}" />
  <taskdef name="launch4j" classname="net.sf.launch4j.ant.Launch4jTask" classpath="${launch4j.dir}/launch4j.jar
	  :${launch4j.dir}/lib/xstream.jar">
  </taskdef>

  <target name="clean">
	<delete dir="${dir.jar}" />
	<mkdir dir="${dir.jar}" />
  </target>

 <target name="create_run_jar">
	<jar destfile="${dir.jar}/mylitienginegame.jar" filesetmanifest="mergewithoutmain">
	  <manifest>
		<attribute name="Main-Class" value="de.gurkenlabs.mylitienginegame.Program" />
		<attribute name="Class-Path" value="." />
	  </manifest>
	  <fileset dir="${dir.buildfile}/bin" />
	  <fileset dir="${dir.litienginebuildfile}/bin" />
	  <fileset file="game.env" />
	  <zipgroupfileset dir="${dir.litienginebuildfile}/lib/" includes="**/*.jar" />
	</jar>
	<launch4j configFile="${dir.buildfile}/dist/mylitienginegame-launch4j.xml" />
  </target>
  <echo message="Please ensure to configure the config.properties file to the default values for the user. 
  Or provide a default config.properties file in any resource folder." />
</project>
```