# RPGMaker MZ Framework

This page is to denote the RPGMaker MZ framework that plug-ins will be built off of. This is to supplement the API provided by them, and to explain the core systems in place, such as 'Scene', 'Window', 'Game_System', and more, objects that it runs off of.  
  
This will also serve as a reference for plug-in development, and potential 'intro to plug-ins' for others that find this page.

## Table of Contents

* [Getting Started](#getting-started)
* [Imports](#import-statements)
* [Annotations](#annotations)
* [Auto-Run Code](#auto-run-code)
* [Loading Files](#loading-files)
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
var Imported = Imported || {};
Imported.Setanta = true;

var Setanta = Setanta || {};
Setanta.GAB = Setanta.GAB || {};
Setanta.GAB.pluginName = "SetantaGabMessages.js";
```

The first line defines an 'Imported' object if it doesn't already exist, this is standard for most plug-ins. Then we give and set a field called 'Setanta' and set it to true, this denotes that a Setanta plug-in has been imported somewhere. Next we define a Setanta object that will refer to Setanta brand plug-ins. Next we are setting the GAB field of that object if it doesn't already exist. Lastly, we are storing the plug-in file name in a variable under the Setanta.GAB object for later use with the plug-in manager.

## Annotations  
  In order to get the Plug-in to work with RPGMaker's Plug-in manager, a set of annotations is needed. Either at the beginning of the file, or just after the import statements, you should include your annotation block. RPGMaker annotations are similar to normal annotations, with only a few differences. Firstly, the first line of the RPGMaker Annotations has the form /*: instead of the traditional /**. This is to help the RPGMaker software distinguish which annotation block is for the Plugin Manager. Let's look at an example annotation

```js
/*:
* @author Setanta
* @target MZ
* @plugindesc Displays a small message window on the map screen with a customizable message
* @orderAfter Visu_MZ_core.js
*
* @param Font Size
* @text font_size
* @desc The font size of the displayed message
* @default 14
*
* @param Enabled
* @text enabled
* @type boolean
* @default on
*
* @command Show Gab Message
* @text 'show_gab'
* @desc Adds a message to the gab window and displays it
* 
* @arg message
* @text 'message'
* @type string  
* @default none
*
* @help:
* This plug-in is used for displaying a short 1 or 2 line message on the left hand side of the screen, outside of dialogues.
* To use this plug-in in game, either make a call to 'Show Gab' and set the argument 'message' to what ever message you want. 
* If you want your message to have 2 lines, make sure to add in the characters \n to specify where the second line starts.
* Alternatively, you can also make a call to $gameMap.showGab(message) as a script call. The message variable here works the same
*
* Setting the font size is as easy as changing the parameter 'font size' to what ever you prefer. However, this plug-in is designed 
* to work with smaller font sizes, so change at your own risk. It may look wonky if the text gets too big
*
* A future feature of this plug-in is to accommodate changing the text color and recognizing the other text based commands as well.
*/
```

The first annotation is <ins>**@author**</ins>, this will fill the author window with what is specified afterwards.  
// Put image here  
  
The second annotation <ins>**@target**</ins>, denotes which version of RPGMaker this plug-in is for. This is not required, but is helpful to prevent use with other versions like MV or VXAce, as this plug-in may not work with those.  
  
The <ins>**@plugindesc**</ins> is used to fill in the Plug-in Description window in the plug-in manager. This is usually a 1 sentence description, and is optional, but usually included.  
//put image here  
    
The annotation <ins>**@orderAfter**</ins> is used when a plug-in relies on another already installed plug-in. This can be common when you have multiple plug-ins from the same person. Order After denotes that on the plug-in list, this must be lower than the specified plug-in. There is also a <ins>**@orderBefore**</ins> annotation that specifies the opposite.  
  
<ins>**@param**</ins> denotes a parameter that the user is able to define directly from the plug-in manager. It is labeled by value specified, and referenced by the plug-in manager in the code by the value after the <ins>**@text**</ins> annotation. A description for the parameter can be given by the <ins>**@desc**</ins> annotation. If a parameter must a specified type, such as 'int', 'boolean', 'char' etc, you can specify that by the <ins>**@type**</ins> annotation as we see for the 'Enabled' parameter. Lastly, using the <ins>**@default**</ins> parameter, we can give it a default value. Note that 'on' and 'off' also work for boolean values.  
//put image here   
  
For any commands, or functions that we want to allow the user of the plug-in to use, we can define some of their information here, such as the command name, via the <ins>**@command**</ins> annotation. We can set the text that the plug-in manager uses to recognize it in the code using the <ins>**@text**</ins> annotation, and as always we can provide a description with <ins>**@desc**</ins>. Any arguments that are needed for this command can be specified below it using the <ins>**@arg**</ins> annotation. We can also give it a description, type, and default values just like parameters.  
//put image here  
  
  
For a more in depth list of annotations, refer to the document [here.](https://docs.google.com/document/d/176S5ldh330fltOy9IEsrcAfeIWGkelWa/edit)
  
## Auto-run Code  
  Sometimes you need some code to run on start up, such as when you need a file to load information, or you NEED functions defined for some reason or another. Thanks to javascripts equivalent to lambda expressions and its nonsensical approach at programming, we can do this two ways, that are mostly equivalent.  
  
The notation for this is either of the following:  
```js 

(function(){
//function code goes here
})();

(() => {
//function code goes here
})();

```

Anything inside of the curly brackets gets executed on start up.  
  
## Loading Files  
  Sometimes we need to load data from files included with the project, such as a json file full of quests, etc. One way to do this using javascript is to make an XML Get Request. If we have a valid filepath for the file, we can do the following:  
```js
getFileContents = function(filePath) {
    //Create Request Object
    var request = new XMLRequest();
    // Open file
    request.open('GET', filePath);
    // Override the message type                
    request.overrideMimeType('application/json');  
     // On Success Do the Following
    request.onload = function(){
        if(request.status < 400) {
            callbackFunction(request.responseText);
            ///or
            callbackFunction(request.responseJSON);
        }
    }
    //Send the Request Through
    request.send();
}
```  
  
Get the response via request.responseText or request.responseJSON, and then pass that to your desired function on success. Use this format, because we can not store the response in a normal way.  
  

## Using Annotated Parameters  
  Above, we seen that we can create parameters that get used by the Plug-in manager, let's see how to use them in the code. Firstly, we can access the plug-in manager through the 'PluginManager' object. When we want to access a parameter, we have to specify the '.parameters' object inside the PluginManager object. Then we specify which plug-in's parameters we are accessing using the plug-in name, i.e. the file name. Lastly, we pass the key, that is, the @text value for that parameter, in square brackets.

Example:  
```js
Setanta.GAB.pluginName = "SetantaGabMessages.js";
/*:
* ...
* @param Font Size
* @text font_size
* @desc The font size of the displayed message
* @default 14
* ...
*/

Setanta.GAB.fontSize = PluginManager.parameters(Setanta.GAB.pluginName)['font_size'];

```

## Defining New Functions  
  In most programming languages, you define a new function as  returnType functionName(parameterList) {}. However in javascript, they said 'ah nah, we don't want to do it that way', and decided that function declaration is going to have the syntax:  
```js
MyFunction = function(parameterList) {
//code stuffs
}
```  
### New Functions on Objects
However, javascript has made it easier to extend the definition of an object, by being able to retroactively define new functions. To do this, we need to access the 'prototype' property of an object, then assign it a function. For example, if we want to add the function showGab(message) to the already defined Game_Map() object, we would do it like so:

```js

Game_Map.prototype.showGab = function(message){
//code stuffs
}

```

### Overwriting functions (on objects)

Sometimes we want to redefine a function thats attached to an object. We've seen this in other languages when we extend an object, we would usually use an @override annotation, or just outright redefine. However, If we want to redefine or add to an already existing function, we need to 'capture' the original function, redefine the function, optionally we can call the captured version, and then define our own code. You will use this a lot to override 'initialize' functions, so let's look at an example where we would be adding a Window_Gab() object to a Scene_Map object during initialization.

```js

Setanta.GAB.Scene_Map_Initialize = Scene_Map.prototype.initialize;
Scene_Map.prototype.initialize = function(){
    Setanta.GAB.Scene_Map_Initialize.call(this);
    var gabRect = this.getGabRect();
    this._gabWindow = new Window_Gab(gabRect);
    this.addWindow(this._gabWindow);
}
```
  
We see that in the first line, we capture the original function, 'Scene_Map.prototype.initialize' in the variable Setanta.GAB.Scene_Map_Initialize. Then inside the newly defined Scene_Map.prototype.initialize function definition, we call the original function, using the .call(this) extension. The 'this' key word works like normal, and the call(this) function instantiates the original function but makes it refer to the current object. Then we see some other code, this is the new code that will also get executed whenever Scene_Map.prototype.initialize is called later. We will look at making new objects and extending objects in the next section.  

## Objects  
  Objects in javascript are fucking weird ok. We have two type of objects, and for all intents and purposes they act the same fucking way. The first object, or notation, is whats called 'json', or Javascript Object Notation. You have seen this before, and it takes the form of the following:  
```json  
{  
    "field1": "val1",
    "field2": "val2",
    ....
}
```  
  
We can dynamically add fields to a json object by simply defining them and giving them a value, as so:
```js
var myJson = {};
myJson.randomField = "randomBullshit";
```
 Which will instantiate an empty object, then add the field 'randomField', and give it the value "randomBullshit". This is a nifty property of js, but it's still bullshit.   
  
Now onto a more familiar approach, that is of course bastardized (because javascript). 
  
We can define a 'constructor' for an object like so:
```js

function My_Object(){
    this.initialize.apply(arguments, this);
}

My_Object.prototype.initialize = function(){
//Code stuffs
}
```

The first function is the 'Constructor', and you are free to define any arguments you want. You will often see .apply(...this); Which is a short hand way of doing it, but often times this will bug out. Next we have to define the initialize function, which is in essence the TRUE constructor of the object. The first function is more of a way to declare the Type of object. Like before, we see that we have to define initialize using the prototype modifier, this is because its a retroactive declaration, and also be js is bullshit. From here, we are allowed to define other functions on this object, and fields as necessary. However, to declare a field for this object, inside any of the class functions we need to define it using the syntax: ```this.fieldName``` which adds the field to the object and makes it an instance field.   
Example:   
```js
My_Object.prototype.doSomething = function(theThing){
    this.somethingField = theThing;
    return "oof";
}
```  
We see that we define the function like usual, using the prototype modifier, and we are adding the field 'somethingField' to the object. After this, whenever we need this function, if we are inside another instance function we can call this.doSomething(something), or if we have reference to it such as obj = new My_Object(), <-- btw, its normal object instantiation, who would have guessed, and we then call it like normal: obj.doSomething().  
  
## Inheritance/Polymorphism 
  In decent programming languages, when we want to create a new class or object based on a pre-existing one, we would do something like:  
```java
class MYClass extends ThatClass {
//code stuffs
}
```   
  
However, in good ol' javascript fuckery, we have to be extra with it. That said, it's similar to overriding a function, except this time we are capturing a 'prototype' of the object we are extending, because that makes a lot of fucking sense. Look below:  
```js

function My_Class(){
    this.initialize.apply(arguments, this);
}

My_Class.prototype = Object.create(Some_Class.prototype);
My_Class.prototype.constructor = My_Class;

My_Class.prototype.initialize = function(){
    Some_Class.prototype.initialize.call(this);
}

```  
For whatever reason this works, and we can continue to add to pre-existing function definitions from the base class as follows:  
```js   
My_Class.prototype.create = function() {
    Some_Class.prototype.create.call(this);
    //our code stuffs here
}
```  

## Game Managers  
  RPGMaker MZ, and RPGMaker in general use a list of objects a 'managers' for certain things. For instance, there is a SceneManager, which is in charge of managing scenes, a GameSystem manager which is in charge of data flow in the game, a GameMap manager which manages the in game maps etc etc. These are usually accessible through global parameters such as $gameSystem or $gameMap, however sometimes like SceneManager, the object is actually 'SceneManager'. All of the managers will be listed below.  
  
## RPGMaker MZ Hierarchy  
  For several systems in the code, there is a hierarchy to them, in the sense that one object contains objects of another type. This can be see with the SceneManager which contains a "Scene_XXX" object, and the "Scene_XXX" object can contain any number of "Window_XXX" objects. I will document as many of them here as I can find and understand.  
    
// Use a Class Diagram to illustrate flow  
  
## Scenes  
  A Scene can be thought of as a container. Its like an invisible bucket that we will with other display items. For example, the Main Menu has a Scene_MainMenu object at its core, and the Scene_MainMenu contains "Window_Status", "Window_Command", and "Window_Gold" objects. Not every scene needs a window however, such as the Scene_Map object, doesnt use a window to display the general map. It does however utilize a "Window_MapName" object to display the name.  
  
### Scene Class Diagram  
  
As you can see, most scenes are built off of other scenes, I will go through each and denote each of the features that scene object has access too, and maybe a description of what those scenes can do if appropriate.  
  
## Windows  
  If you can see it in the game, it is most likely inside a window. A window is a component that allows items to be displayed to screen, whether its a menu window, or even the Gab Window. This is the building block for a lot of menu related functions. Just as there are several Scene types, there are just as many Window types. Just as before, many windows build off of other windows as well. See below for more details.  
  
//Use Class Diagram for Windows here  
  
Just like scenes, I will attempt to denote each window class and all its features, and possible a description of what they are for or can do if needed.  
  
## Game System  
  
## Game Map  
  The Game Map is an object of type Game_Map(), a shocker i know. It is accessible through the global variable $gameMap. The game map contains the current map information, such as events, location data, etc. Generally whenever you make a class that override the Scene_Map class, the game interpreter will try to call whatever Scene_Map function you are trying to create THROUGH $gameMap. This will often lead to errors if you do not also define the same function for the Game_Map class. I am not 100% sure why this happens, but it does. The Game_Interpreter is currently a big ass mystery to me.  
  
## Actors  
  Actors in the game refer to the characters listed in the Database portion. Each actor comes with fields for Name, Nickname, Class, etc and an actor_id. Their id is their place on the actor list, e.g. Default Character at 001 has id 1. Actors can be accessed through $gameActors, however at the present time I am unsure how to specifically grab one or another actor.  
  
## Graphics  
  A 'Graphics' object is used a lot through out the code. RPGMaker has official API documentation on it [here](https://developer.rpgmakerweb.com/rpg-maker-mz/Graphics.html)