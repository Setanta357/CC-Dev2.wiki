# RPGMaker MZ Framework

This page is to denote the RPGMaker MZ framework that plug-ins will be built off of. This is to supplement the API provided by them, and to explain the core systems in place, such as 'Scene', 'Window', 'Game_System', and more, objects that it runs off of.  
  
This will also serve as a reference for plug-in development, and potential 'intro to plug-ins' for others that find this page.

## Table of Contents

* [Getting Started](#getting-started)
* [Annotations](#annotations)
* [Auto-Run Code](#auto-run-code)
* [Using Annotated Parameters](#using-annotated-parameters)
* [Defining New Functions](#defining-new-functions)
* [Objects](#objects)
* [Inheritance/Polymorphism](#inheritancepolymorphism)
* [Game Managers](#game-managers)
* [RPGMaker MZ Hierarchy](#rpgmaker-mz-hierarchy)
* [Scenes](#scenes)
* [Windows](#windows)
* [Game System](#game-system)
* [Game Map](#game-map)
* [Actors](#actors)
* [Graphics](#graphics)
<hr>

## Getting Started  
  To get started, you will need a text editor, preferably one with syntax highlighting, and auto complete.  
  
Plug-in js get placed in the game/js/plugins file. To add the plug-in to the game, you will need to open the plug-in manager, and ensure the check box next to the plug-in is checked. If the plug-in is not on the list, double click the first empty row, this will launch a window to find the plug-in you wish to add.
  
Each plug-in may come with a set of parameters, these will be displayed on the left most window of the plug-in manager. We can define these in the plug-in code using annotations and set their default value.  
  
### Starting the Code  
  
The very first code included in a plug-in should be the import statements. Due to javascripts nature, you can assign a value to an object if the object is already defined, or you can set it to a new object, e.g. Imported = Imported || {};  
  
Importing at the beginning of the file allows for compatibility, amongst other plug-ins, in the case that one plug-in relies on another, this is a method used to denote that another plug-in has been imported.  
  
### Import Statements  
```js
var Imported.Setanta = Imported.Setanta || {};
Setanta.GAB = Setanta.GAB || {};
Setanta.GAB.pluginName = "SetantaGabMessages.js";
```

The first line adds a field, 'Setanta', to the global 'Imported' object. In other plugins, if Imported.Setanta already exists, then they will know that another Setanta Plug in is available. The second line defines another Global object, but is given the field GAB, which helps denote that this object is from the Gab Messages plug-in we are making. Lastly, Setanta.GAB.pluginName contains the value 'SetantaGabMessages.js' which is the name of the plug-in file, this will be helpful later when we are using the plugin manager. 

## Annotations  
  
## Auto-run Code  
  
## Using Annotated Parameters  
  
## Defining New Functions  
  
## Objects  
  
## Inheritance/Polymorphism 
  
## Game Managers  
  
## RPGMaker MZ Hierarchy  
  
## Scenes  
  
## Windows  
  
## Game System  
  
## Game Map  
  
## Actors  
  
## Graphics  
  