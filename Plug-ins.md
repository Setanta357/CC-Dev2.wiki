# Plug-ins

## Description

This section of the wiki will cover which plug-ins are used in the game, how to use them, and lastly how to create new ones. In general most of the pre-made plug-ins allow some modifications via the "Plug-in Parameters" section, those will also be specified for all relative plug-ins.


## Current Plug-ins
* [Gab Messages](#setanta-gab-messages)
* [Quest Log](#setanta-quest-log)  
// Setanta Progression System  
// Setanta Status Window  
//Visustella Core MZ Plugin  
//Visustella Messages Plugin  
//Text Image plugin  
//Galv Message Bust  
//Galv VN Choices  
  
  
## Making Plug-ins

### Making the JS File

All plug-ins for RPGMaker MZ are javascript files, therefore you will need an editor that supports .js files. The one currently used is VSCode, as it is lightweight, easy to use, and provides text-completion and syntax highlighting.
  
### Code Layout

In general, most plug-ins start with either some comments describing the name of the plug-in, version number, release date etc, or an import statement.  
  
We will follow the format designated below  
```
// Plug-in name  
// Target Software, e.g. RPGMaker MZ  
// filename.js  
// Version number - description  
// Terms and Conditions  
  
var Imported Setanta = Setanta || {}  
Setanta.IMPORT_TYPE = Setanta.IMPORT_TYPE | {}  // Import type refers to a shorthand summary of what this
// plug-in is for  
/*:
* @plugindesc plug in description here
*
* @author Setanta
*
*@param parameter // this shows up in the MZ plug-in manager window for easy access
*
*
*@help
* Everything below this line appears in the Help window of the plug-in manager.
*/

(function(){
 //Any code to automatically run on startup
})();

//Any code that may override or extend other functionalities

//-----------------------------------------------------------------------------------
//  COMMENT BLOCK DESCRIBING THE CODE BELOW THIS LINE UNTIL THE NEXT COMMENT BLOCK
//-----------------------------------------------------------------------------------
```


### Setanta Gab Messages

**Description:**  
This is a small plug in that allows the dev to display a 1 or 2 line message in a small box on the top left hand side of the screen. This plug-in is built *into* the Scene_Map object. The Scene_Map initialize function is extended to include a "Window_Gab" object.  
Parameters for the plug specify the Font Size, and whether the plug-in is Enabled/Disabled.  
  
A function "showGab(message)" was also added to the Game_Map object to allow script calls to open and display the window as well. This was to do two things. The first being it was needed to make the plug-in work. Second was so the Dev could use it with other plug-ins, such as a Day/Time system and other notifications.  
  
The Window_Gab class was built on top of the Window_MapName object to make use of the Fade-In and Fade-out features. Only the Update and Draw text functions were modified to work with Gab Messages specifically. The window changes shape based on the input size. 1 line with less than 360 px in width is displayed with "center" alignment. Over 360 px, the output is "left" aligned. For multiple lines, the longest width line is chosen to determine the overall window width. To have multiple lines, the Dev must input the '\n' character between lines.

<p align="center">
  <img src="https://i.ibb.co/wpzFDM7/sample3.png" />
</p>
<p align="center">
  <img src="https://i.ibb.co/pfCRHYg/sample2.png" />
</p>
<p align="center">
  <img src="https://i.ibb.co/7v0pC1v/sample1.png" />
</p>

  
### Setanta Quest Log  
  
This is currently in development. It is built on top of the Window_HorzCommand, Window_ItemList, and Window_Base objects. The main scene object is built off of Scene_MenuBase. The quests themselves will be stored in a Quests.json file saved under data folder.  
A XMLHttpRequest will most likely be made to get the contents of the file and load them into $gameSystem._quests. The $gameSystem._quests object will contain a list of ALL quests, a list of active quests, and a list of completed quests. The quests will have the following structure   
```json
{ 
   "quest_id": "quest_id",
   "title": "quest_title",
   "description": "quest_description",
   "quest_steps": "step_count",
   "current_step": "cur_step",
   "quest_step_description": ["quest step desc"],
   "quest_step_resolution": ["","quest step resolution"],
   "actor_id": "actor_id",   //this field is optional if the quest is attached to a character
   "status": "quest_status", //inactive, active, completed
   "completion_message": "comp_msg",
   "game_variable": "game_var"
}
```

The steps and resolutions arrays will be equal, however, the resolution array will always be started with an empty string. Due to the nature of the displaying program, it will use the current_step to figure out which string to display. Resolution 1 would be the resolution for quest step 0, and so on until the end.  
However, if a final message is desired upon completion, a field "completion_message" is included.  
  
As of 12/20/2021 the following features have been drafted up:  
* Accessing data from quests.json  
* Allow Quests in json file to be updatable, to allow incremental quest development  
    * Said update will not affect "current_step", so old saves will still work and maintain progress

Next Development steps include:  
* Building the Quest List based on Selected Command
* Giving the Quest Description Window a quest object to display
* Having the Quest Description Window Display the Quest contents
* Set a quest_variable field for each quest to allow further compatibility with Events
* Allowing parameter defined Font Size
* Allowing Parameter defined Font Colors for "active", "completed", "completed_steps", "active_step", "activeCmdColor", "completedCmdColor"

