This guide shows you how to create a new Eclipse project for the **LITIengine** from scratch.

> We've only been using Eclipse as IDE for game development with the **LITIengine**. Feel free to describe the process for any other IDE.

## Create new Project
* Open up your eclipse workspace (or create a new one).
* Create a new java project

## Setup the Dependencies

Basically you have two options to use the engine:

1. Using a released library ([here](https://github.com/gurkenlabs/litiengine/releases))
2. Downloading the source code ([here](https://github.com/gurkenlabs/litiengine.git))

### Using the library

To reference the **LITIengine** with a released library, you can simply download any release you desire from [here](https://github.com/gurkenlabs/litiengine/releases) and unpack it on your machine. 
We suggest to create a _lib_ folder in your java project where you can store the unpacked engine library files.
* Navigate to Project *Properties/Java Build Path/Libraries*
* Click *Add JARs...* and search for the **litiengine.jar** file in your *lib* folder
* Expand the **litiengine.jar** library in the *JARs and class folder on the build path* tree
* Also add the *lib* folder as *Native library location*
* Apply the changes by clicking *OK*

### Using the source code

Get the source code of the **LITIengine** from [here](https://github.com/gurkenlabs/litiengine.git).
Unpack it to any location you want. The source code comes with an eclipse project, so you just need to import *Existing Projects into Workspace* and specify the extracted folder.
* Navigate to Project *Properties/Java Build Path/Projects*
* Click *Add...* and search for the *litiengine* project in your workspace
* Expand the *litiengine* project in the *Required projects on the build path* tree
* Add the *litiengine/lib* folder as *Native library location*
* Apply the changes by clicking *OK*

### Using Maven
* TODO: Describe this

### Using Gradle
* TODO: Describe this

## Test the setup by running the game
Create a class with an application entry point as follows:
```java
  public static void main(String[] args) {
    Game.init();
    Game.start();
  }
``` 
Make sure to import 
```java
import de.gurkenlabs.litiengine.Game;
```
This simple example should spawn an empty window with the title *LITIengine Game 1.0 - The ultimate java game engine*. By default the mouse is locked to the game window so you might wanna close the frame with `Alt - F4` on windows or the respective shortcuts on linux and mac. 
In a more sophisticated game you will most likely bind some other key (like `ESC`) or provide a GUIComponent to exit the application.

[[images/empty-game.PNG]]