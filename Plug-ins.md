# Plug-ins

## Description

This section of the wiki will cover which plug-ins are used in the game, how to use them, and lastly how to create new ones. In general most of the pre-made plug-ins allow some modifications via the "Plug-in Parameters" section, those will also be specified for all relative plug-ins.


## Current Plug-ins
* [Gab Messages](#setanta-gab-messages)
* [Quest Log](#setanta-quest-log)  
* [Progression System](#setanta-progression-system)  
* [Auto-Updating Sprites](#auto-updating-sprites)  
* [Galv Message Busts](#galvs-message-busts)  
* [Bust Mod](#bust-mod)  
* [VN Choices](#vn-choices)  
* [Day/Time](#daytime-system)  
* [Status Window](#status-window)  
* [Scene Player](#scene-player)
  
  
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
  
The Quest Log plug-in is mostly complete. When the game is loaded it will check the Quests.json file saved under the 'data/' directory. The directory and the filename can be changed by a plug-in parameter, but the file type will still have to be a json. The json is formatted as below:  
  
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
  
The plug-in loads the quests found in this file into a local storage variable called Setanta.QL.quests.  
Depending on how the game starts, the plug-in will then do 1 of 2 things.

**New Game**  
  
On a new game, the plug-in will then wait until the Game_System object is initialized, then add a field '_quests' which will contain 3 arrays:  
* quests  
* active  
* completed  

Then it will fill the quests array with the Setanta.QL.quests array.  
  
**Loaded Game**  
  
On a loaded game, the plug-in will check the loaded quests against the previously stored quests. If there are differences in any of the fields except the status and current step fields, it will update the stored quests with their updated counter parts, while maintaining the current quest step. IF an update will cause a quest to be 'incomplete', that is the quest_steps value is now larger than the current_step value, it will then move the quest from 'completed' to 'active'
  
**Display**  
  
The display of the plug-in, that is, the quest log itself, contains 3 windows. The top window is the "Category Window" that contains the 'symbols', i.e. Buttons, that denote which list of quests get loaded. When the quest log is loaded, the plug-in 'selects' the first symbol so that it turns the window active. This is to ensure compatibility with touch screen players. 'select' in this context just means the cursor highlights the option, but does not activate it.  
  
Below the Category Window resides 2 evenly sized windows, each taking up half of the remaining display, split vertically. On the left is the 'Quest List' window, which will display all the quests in the activated category, on the left is the 'Quest Description' window which will display the contents of a selected quest.  
  
The Category Window is based on the Window_HorzCommand class and therefore is able to handle the 'addCommand()' function for each of the commands. The 'Quest List' window is based on the Window_ItemList which allows it to have 'selectable' items. The handlers for both the categories and the quest list window are set in the Scene_QuestLog object upon the respective window creation.  
  
Note that the category window is based below the 'helpAreaTop' window, which refers to the bottom of the help button window provided by VizuStellas core plug-in.  
  
The quest description window is based on the Window_Base class and gets populated with the quest info that is passed to it by the Scene_QuestLog object. When no quest is passed to it, the window will display a 'No Quest Selected'

  
### Setanta Progression System  
  
This is a custom progression system that is independent of the games progression system. a Game_ProgressionSystem object gets added to the Game_System() object on creation. The Progression System will allow for a user to do the following:  
* Add a Character
* Add Exp Points to Character
* Level a Character Up
* Change Character Outfit
* Change Character State
* Add Character Outfit
* Add Character State  
  
The user can only do these things once an actor has been added to the progression system. If the actor hasn't, nothing will happen. The core aspect of the progression system lays in the levels and outfits. When the character 'levels up' their outfit will automatically be changed to the respective one.  
  
Any call made to the progression system for a character that has not been added to the system will result in nothing happening. Note that if you also use the Auto-updating Sprites plug-in the 'addOutfit' function is overridden.  
  
The progression system added to the games $gameSystem object via the _progressionSystem object. 
  
**Adding a Character**  
To add a character, you will need their actor_id, but you can also include the maxLevel they can create, and if they have an outfit per level.
To add the character to the progression system make a call to $gameSystem._progressionSystem.addActor(actor_id, maxLevel, hasLevelOutfits), where max level and hasLevelOutfits are optional. Max Level is a integer while hasLevelOutfits is a boolean.  
  
**Adding Exp**  
To add exp to a character in the system, you need their actor_id and exp points. By default, if the exp points put the character over the point limit for their level, it caps it to the level max.   
Then you make the call to $gameSystem._progressionSystem.addExp(actor_id, expToAdd);  
  
**Leveling Up**  
By default, characters are not able to level up automatically. A separate call to the level up function will have to be made. This is to prevent bugs from exp exploits that may occur. To level up, the character must have sufficient exp points, then a call to $gameSystem._progressionSystem.levelUp(actor_id, forceLevel) is made. Force level is a boolean used to tell the system that the character can level up even without the necessary exp points.  
  
Other functions that work in similar manners are:  
* addOutift()  
* addState()  
* changeOutfit()  
* changeState()  
  
The addOutfit() function here is unique and takes 3 parameters, the actor_id, outfit_name, outfit_index. The index denotes the spot in the outfits array that it will be placed. This is so the user can ensure that outfits are in a prescribed order for any other uses. In this case, the Auto-updating Sprites uses this index to refer to the sprite sheet index. The rest take the actor_id and a string denoting the value being added or changed to. 
  

Lastly the 'get' functions are as so:  
* getActor()  
* getActorOutfit()  
* getActorState()  
* getActorLevel()  
  
Other get functions are used internally such as getActorIndex and getOutfitIndex respectively.
### Auto-updating Sprites  
  
This plug-in is built off of the Progression System plug-in, and is there for a tier 2 plug in. The Progression System MUST be active for it to work. The functions for Game_ProgressionSystem.prototype.addOutfit and several Game_ActorProgression functions are overridden to work with the the new '_hasSprite' array that gets added and used in the base Game_ActorProgression object.  
  
The '_hasSprite' array denotes whether there is a respective sprite in the sprite sheet associated with this character that can be used. The index of the outfit in the _outfits array denotes the index of that outfit on the sprite sheet. Ensure that all sprite sheets are set accordingly.

When an outfit is changed, if it is denoted that there is a sprite for it, the corresponding sprites get updated. These sprites are the party sprite, and the event sprites.  
  
For the party sprite the $gameActor.actor(actor_id)._characterIndex gets updated to the outfit index, then the $gamePlayer get's refresh.   
  
For the Event's to also be updated, data in the $dataMap object gets updated to reflect the new changes to both the _characterIndex, and the _characterName if necessary. To tell the Plug-in which events should be updated, the user will have to enter a string, or strings separated by ',', that denote eventPageNumber_actorId, e.g. 0_2,1_2.  The plugin then loops through all the $dataMap events, and checks the note sections for these strings, and updates their pages '.image' field accordingly. For the events to update in real time, a call to the corresponding $gameMap._events[event_id]'s 'setupPage()' function must be made. However, you can also just do this for all event's if necessary.  
  
To ensure the changes are maintained across maps, the Scene_Map.prototype.createDisplayObjects() function is overridden to also include a call to the function that updates the events with the correct sprites.
   
  
### Galv's Message Busts  
  
Galv's Message Busts works on the select 'Face' for the message window, and pulls up the corresponding image from img/pictures. It uses the index of the face from the face sheet 'Face' to select the corresponding 'actorName_indexNumber'  
  

### Bust Mod  
  
The bust mod extends Galv's Message Busts and works off of the Auto-updating Sprites plug-in. 
The Auto-updating Sprites plug-in works off of outfits, states, and spritesheet names being added to the progression system, then updating the visible sprites when the change is made. When the values are changed, they are saved in the Progression System AND the $gameActors object. 
  
Because of this, when a text window is made, due to Galv's mod, it will look up the Bust image that correlates to the face selected. For this mod however, it changes the parameters of what and where the Message Bust System looks.  
  
By default, if an actor isn't in the progression system, then the Message Bust plug-in works like normal. However, if they are in the progression system, then it does the following:  
1. Gets the character name from the Face image used
2. Uses the name to get the actor_id
3. Uses the actor_id to find the progression system Actor
4. Gets the Actor spritesheet name
5. Gets the Actors Outfit
6. Gets the Actors State
7. Builds the Bust filepath as so: ```spriteSheetName/outfitName/actorState/faceIndex.png```  
  
It also changes the condition that the Message Busts plug-in uses to check to see if the sprite has changed. Normally it uses $gameMessage.faceName() + '_' $gameMessage.faceIndex() to check.However, now, if is determined the character is in the progression system it will rebuild the filepath from before and check if it is the same. This avoids the hundreds of repeated calls during the update calls for $gameMessage.  
  
Using the sprite sheet as the reference for the filepath allows further compatibility with the Sprites plug-in, and prevent's issues with having to have multiple 'face' files. The 'Face' file can still be named as the character is named.  
  
To ensure the Mod works with your characters, ensure the parameter for 'Actors' is filled in with the names of the face images you use. Keep a standard, i.e. make sure if you name a Face file with an uppercase, all your other files follow that format, AND that the name you enter into the parameter is also uppercase. The 'Actors' parameter is array based, so ensure you fill in the zero index with a throw away name. Order your Actors appropriately by actor_id.  
  
The way this mod checks to see if an actor is in the progression system or not is by checking against the Actor array to get the actor_id, and then seeing if the 'Actor' object it gets back from the progression system using that actor_id is null or not. If the character is not in the progression system, then this mod defaults back to the original execution.  
  
### VN Choices  
  
The the VN Choices comprise of 3 plug-ins: Galvs_VNChoices, HIME_DisabledChoices, and HIME_HiddenChoices.  
  
Galv's VN choices plug-in works off of the Game_Message and Game_Choices objects, and uses the VNChoices.png file that gets put into img/system folder. The plugin is applied automatically. To apply the appropriate background to the choices, the plug-in parses the choice text for **\b[x]**, and uses the value in x to determine from the 'top' which background in VNChoices.png to use.  
  
HIME's plug-ins work independently of Galv's plug-in, and affect the Game Choices data directly. For this plug-in to work, either script calls, or plug-in calls must be made directly BEFORE a choice list in the Event code. Each plug-in parses a condition using the eval function. The eval function takes a string and, if that string is 'code', then it will evaluate it and return a value. In this case, these conditions need to return a boolean value.  
  
For disabling a choice, the corresponding choice has a value ._disabled which gets set to true. This will cause the choice to be displayed, but greyed out and un-selectable. For hiding a choice, this plug-in splices it from the choices array, which will result in it not getting displayed at all.  
  
### Day/Time System  
  
The day time system is still in development. However, it is a system that will keep track of the day and time, as well as applying any screen filters specified.  
  
This plug-in will use a Gregorian calendar system that tracks the Month, Day, and Year, as well as the Hour and Minute. It will use an array for the Month Names:  
```["", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December", "January", "February"]```  
and a corresponding array that tracks the days of each month:  
```[0, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31, 31, 28]```   
And finally, an array to track the day names:   
```["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"]```   
**NOTE:** The ordering of the the above arrays are chosen to work with the formula below.
  
The user will define the start year. The plug-in will then use the Leap Year formula to determine whether the year is a leap year. If it is, the plug-in will change February's days to 29.   
A leap year is defined as the following:  
1. If the year is evenly divisible by 4, go to step 2. Otherwise, go to step 5.
2. If the year is evenly divisible by 100, go to step 3. Otherwise, go to step 4.
3. If the year is evenly divisible by 400, go to step 4. Otherwise, go to step 5.
4. The year is a leap year (it has 366 days).
5. The year is not a leap year (it has 365 days).
  
To calculate day of the week, the following formula will be used:  
W = (k + Math.floor(2.6m - 0.2) - 2C + Y + Math.floor(Y/4) + Math.floor(C/4)) % 7 


where denotes the integer floor function,
k is day (1 to 31)  
m is month (1 = March, ..., 10 = December, 11 = Jan, 12 = Feb) Treat Jan & Feb as months of the preceding year  
C is century (1987 has C = 19)  
Y is year (1987 has Y = 87 except Y = 86 for Jan & Feb)  
W is week day (0 = Sunday, ..., 6 = Saturday)  
  
Here is a potential implementation:  
```js
let isLeapYear = function(year){ 
    if(year % 100 == 0){
        return year % 400 == 0;
    }
     return (year % 4 == 0);
} 


let getDayOfWeek = function(day, month, year) {
    let months = ["", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December", "January", "February"];
    let monthCode = [0, 3, 6, 1, 4, 6, 2, 5, 0, 3, 5, 0, 3];
    let daysInMonth = [0, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31, 31, 28];
    let daysOfWeek = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];    
    let yearCode = ((year % 100) + Math.floor((year % 100) / 4)) % 7;
    let centuries = [17,18,19,20,21,22,23];
    let centuryCodes = [4,2,0,6,4,2,0];

    var dayVal = yearCode + monthCode[months.indexOf(month)] + centuryCodes[centuries.indexOf(Math.floor(year / 100))] + day;
    if (isLeapYear(year)) dayVal -= 1;
    dayVal = dayVal % 7;
   return daysOfWeek[dayVal];
}  
```  
  
This implementation follows the guide [here](https://artofmemory.com/blog/how-to-calculate-the-day-of-the-week/)  
   
**List of Functional Requirements**  
* FR1: Track the Date  
* FR2: Track time of day  
* FR3: Set start date  
* FR4: Set start time  
* FR5: Advance Day
* FR6: Advance Time
* FR7: Advance day if time goes from last to first
* FR8: Advance Month
* FR9: Advance Month if day goes over limit
* FR10: Advance Year
* FR11: Advance Year if Month goes over limit
* FR12: Allow Gab Output of Date Time
* FR13: Allow Date Output Formatting
    * Default formatting via Parameter
    * Custom Formatting via Plug-in Function
    * Reset default via Plug-in function
* FR14: Allow a user to set variables for day,month,year,timeOfDay (in that order)
* FR15: Allow a user to set Switches for each day of week starting with Sunday, e.g. 144,145,146,147,148,149,150
* FR16: Allow Output choices for Full Day/Month or for Short Day/Month ("Monday" vs "Mon", "February" vs "Feb")
* FR17: Allow user to Set and Get any Day, Month, Year, timeOfDay
* FR18: Allow user to define times of day via Parameter
* FR19: Allow user to define month in terms of String and Int
* FR20: Allow user to set Common events for each of the following:   
    * Advance Time of Day
    * Advance Day    
    * Advance Month  
    * Advance Year   
    * Change Time    
    * Change Day    
* FR21: Allow user to enable/disable Gab Message
* FR22: Parse formatting characters 
    * %FM for Full Month
    * %SM for Short Month
    * %DM for Digit Month
    * %FD for Full Day
    * %SD for Short Day
    * %YYYY for 4 digit year
    * %YY for 2 digit year
    * %TD for time of day
* FR23: Allow user to specify any Screen Tints 
    * Using RGBA values
    * Using 6 Char Hex Codes
    * Using 3 Char Hex Code

### Status Window  
  
As of 1/10/2022, the status window is planned, but not implemented. The status window will be added to the main menu, and the plug-in itself will replace the default 'status window' that the main menu provides. The status window will have a title 'Characters', and inside the window, will be a horizontal list of select-able items. These items will contain the name of the character, and a bust image of the character. For characters not yet met, the name will be 'Unknown', and the image will be a grey-ed out portrait of them. Buttons may or may not be added to assist touch players with scrolling. When a portrait is double clicked, or 'enter' is pressed, the window will be replaced with a whole profile window of the character. This status window will work in conjunction with the Progression system, but will also have its own set of data saved under a 'Profile.json' file located in the data folder. The profile window will also allow the user to transport to the character, or have the character summoned to them. On summon, it adds the character to the party. For fast travel to work, a common event for transporting to where that character is must be defined. This will mean some very tedious work generally. If the location is '-' or 'unknown' then fast travel will be disabled.

![Test](https://i.ibb.co/qmLS2yt/Untitled.png)  
  
The format of the 'Profile.json' file will be as follows:  
```js
    [
        {
            "actor_id": actor_id,
            "description": "enter a description here, any \n[d] will be translated, and \n will be processed after",
            "locations": [["sunday_morning","monday_morning", "tuesday_morning", "thrusday_morning", "friday_morning", "saturday_morning"],
                          ["sunday_noon",   "monday_noon",    "tuesday_noon",    "thrusday_noon",    "friday_noon",    "saturday_noon"],
                      ["sunday_afternoon","monday_afternoon","tuesday_afternoon","thrusday_afternoon","friday_afternoon","saturday_afternoon"],
                          ["sunday_evening","monday_evening", "tuesday_evening", "thrusday_evening", "friday_evening",  "saturday_evening"],
                          ["sunday_night","monday_night", "tuesday_night", "thrusday_night", "friday_night",  "saturday_night"]],
            "fast_travel_event_id": event_id
        }
    ]
``` 
  
All subsequent display information, such as 'status', 'current exp', and 'exp to next level' are gained from the progression system. The displayed image is ALSO gained from the progression system. However, instead of a bust image, this might be changed to a 75 - 85% full character image, which will most likely be stored in its own folder 'profile', but that has yet to be determined

### Scene Player  
  
The scene player works by using a json, and an image set. 

**Images**  
The img set to be used must be in a folder inside of img/scenes. Inside the folder, each image must be labeled incrementally. It is recommended to start with img 1.png. The next images will then be labeled 2.png 3.png and so forth.  
  
**JSON**  
In the data/scene folder, jsons containing scene information will be stored. These jsons will be formated as so:  
  
```js
{
    img_set_name: "name_of_image_folder",
    img_sets: [[start_img, end_img],[start_img_2,end_img_2]...[start_img_n,end_img_n]],
    dialogs: [["dialog_line_1","dialog_line_2"],["dialog_line_3","dialog_line_4"],...["dialog_line_n-1","dialog_line_n"]],
    delay: transition_delay
}
```
 
Here, the img_set_name, is the name of the folder that the related images will be stored in. img_sets are the range of images to be 'repeated' to emulate animation. The arrays inside img_sets each contain only 2 elements, the start image number and the end image number. Each array of
img numbers corresponds with a set of dialog lines in "dialogs". Each line in dialogs must be preceded by a name, using the following format:  
`\\n[d+]`  
Lastly, the delay is the amount of frames to wait between images. The smaller the delay, the faster the animation, as well as the inverse. This is to allow finer tuning.  
  
**Playing Scenes**  
  
To play a scene, use the command $sceneLoader.loadScene("scene_name") where "scene_name" is the name of the json file with the scene information. Note that the Scene_Play object creates a blurred out version of the background without added tint. This feature may be added later, as well as an
option to blur the background upon creation.
