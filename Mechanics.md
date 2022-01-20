# Mechanics  
  
This page covers the mechanics included in the game.  
  
A mechanic is any included system in the game. This includes things like the Quest Logs, or the Day/Time systems. Look below for more information on a given mechanic.

## Table of Contents  
* [Gab Messages](#gab-messages)  
* [Quest Log](#quest-log)
* [Progression System](#progression-system)
* [Character Busts](#character-busts)  
* [VN Choices](#vn-choices)  
* [Preferences](#preferences)  
* [Day and Time](#day-and-time)
* [Powers](#powers)

<hr>  
  

### Gab Messages  
  
This is a notification-like system that displays custom messages inside a small message window on the top left of the screen.  
  
The messages are built into the Game_Map object and will display in the background. They are designed in a way so as to not interfere with the input from the player and allow them to freely move while the message is displayed.
  
**Displaying a Message**  
  
To display a message, you need to make a call to the plug-in command 'Show Message', or a script call to $gameMap.showGab(message). The system is able to handle up to two lines of text fairly easily. No more than 1/2 the width of the game window is allowed however.  
  
**Changing parameters**  
  
by default, the messages are active, and have a 14 point font. These are changeable either through the plug-in manager, or by calls to Setanta.GAB.status(enabledStatus) and Setanta.GAB.fontSize = fontSize respectively.  
  
<hr>  
 
### Quest Log  
  
The quest log is a core mechanic of the game. It tracks and displays quest information pertinent to any unlocked quests in the game. The quests are saved in the quests.json file under the data/ folder. The plug-in developed for this mechanic is produced to also work with the Gab Messages, and Progression Systems.

To add a quest to the game, add an entry to the quests.json file in the form of:  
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
  
<ins>*Quest Id:*</ins> This is a unique identifier to the given quest, use a numerical value for this field  
  
<ins>*Title:*</ins> The displayed title for the quest, use a string  
  
<ins>*Description:*</ins> A short description of the quest, use a string  
  
<ins>*Quest Steps:*</ins> A numerical value denoting the amount of steps a given quest has.  
  
<ins>*Current Step:*</ins> A numerical value denoting the current progression of the quest, default starts at 0  
  
<ins>*Quest Step Description:*</ins> This is a string that gets displayed in the Quest Description window. All of the step descriptions get displayed up to the current step  
  
<ins>*Quest Step Resolution:*</ins> This is a message that gets displayed after successfully completing a given step. This field is completely optional.  
  
<ins>*Actor ID:*</ins> A numerical value denoting the character this quest can be attached to. This is for compatibility with the Progression System. It is optional.  
  
<ins>*Status:*</ins> This denotes whether the quest is 'inactive', 'active' or 'completed'. If a quest is inactive then it hasn't been discovered by the player. 'active' means the player has discovered it, and working though it, 'completed' is if the player completes the quest. 
  
<ins>*Completion Message:*</ins> This is a string message to display once the player completes the quest, it is optional  
  
<ins>*Game Variable:*</ins> This is a numerical value denoting which game variable this quests "current_step" is tied to. This field is to allow easier use with event creation for events that are based on quest progress.  
  
  
  
**Updating a Quest**  
  
If a quest is a WIP, you can still add it to the quests.json file. When the game loads it will check to see if any saved quests do not match up with the quests from quests.json. It will re-label any quest step descriptions and resolutions. If it detects a discrepancy between the amount of quest steps however, it will do one of two things.
1. If the new amount is less than the old amount, it will throw out the old quest and replace it entirely with the new quest, and reset the related game variable to 0.
2. If the new amount is more, it will check the quests status, if its complete, it will put the quest on 'active' status, and remove it from the 'completed' category. 
  
  
  
**Adding a Quest**  
  
Adding a quest in game is done through either the plug-in command for 'Add Quest', or through a call to $gameSystem.addQuest(questId). This will add a quest to the list of active quests if it not already there. It will not add the quest if the quest is in the completed category.
  
  
  
**Progressing a Quest**  
  
If a player has made sufficient progress and can go to the next quest step, the you would either call the plug-in command for 'Next Quest Step' or make a call to $gameSystem.incrementQuestStep(questId). If progressing the quest causes it to be complete, these commands will automatically put it in the 'complete' category.  
  
  
  
**Completing a Quest**  
  
Quest completion can be automatically handled through incrementing the quest step. However if you wish to manually complete the quest, or force complete, that is, make it complete without finishing the quest steps, then you can call the plug-in command 'Complete Quest' or make a call to $gameSystem.completeQuest(questId).   
  
  
### Progression System  
  
The Progression System will include multiple plug-ins, the ProgressionSystem, the ProgressionSprites, and the MessageBustMod plug ins. In general, a character that will be able to be leveled up will be added to the progression system. For this project, there are 6 levels, 0 - 5. 0 denotes that they have been added to the system, i.e. the character has been met/introduced. The character will automatically be set to level 1 once their first 'corruption' scene takes place, that is the first time you cast your spell on them. The levels and descriptions are listed below.
  
Level | Points Needed to Unlock | Description of Level
---|--- | ---
0 | 0 | Base Level for character added to Progression System
1 | 10 | Low Level Actions Unlocked
2 | 20 | Medium Level Actions Unlocked, Slight Personality Change
3 | 30 | High Level Actions Unlocked, Inhibitions Lowered
4 | 45 | Mind Control Unlocked with Noticeable Personality Changes
5 | 75 | Final State, Entirely Devoted, Broken
  
The progression system, for most characters, will work in tandem with a set of outfits the character can be put into. Most characters will have an outfit based on their level, and when added to the progression system, it can be noted that they have 'level outfits'. For the characters with level outfits, they will not only need the respective character images, but also the sprites on the sprite sheet. In order the spritesheet will go from 0 or 'default', 1 'level 1', 2 'level 2', 3 'level 3', then on the second row 4 'level 4', 5 'level 5'. I am currently unaware of the largest size the sprite sheet is allowed to be, so for now its capped at 8 sprite sets.  
  
**Character Images**  
The progression system allows denotation of outfits and states. An outfit is the outfit the character wears, and the state refers to the effects added to the outfit. For starters, the states include default/wet/white, but may be expanded in the future.  
Since this mechanic works off of the MessageBustMod, images will be saved following this format:  
```img/pictures/character_name/outfit/state/numberOfFace.png```  
  
As a safety measure, each character should also have a set of images saved in the img/pictures directory as so:
```
img/pictures/characterName_1.png
img/pictures/characterName_2.png
...
img/pictures/characterName_8.png
```
  
The images are used for characters that aren't in the progression system yet, or ones that don't get added at all.  
  
**Adding Characters**  
For the characters that will get added to the progression system, upon their introduction, or the scene that they first pop up at, they get added to the system and their level gets set to 0. This corresponds with all the default outfits and states as well. The character will only be able to get to 'level 1' once their respective scene plays where the MC casts his first spell on them. In the prologue, this happens almost instantly with Rosaline, but other characters like 'Lisa' get introduced before they get promoted to level 1.  
In general most characters will have the same amount of max levels and have the sprite outfits to go with the level so you don't need to set those variables on calling the plug-in command to addActor.  
  
**Leveling Up**  
In general, from level 0 to level 1 is going to be done by a force level type of level up call. However, all the other levels will be done using the normal level up call without the force level. To be able to level up, the character will need sufficient exp points, that is, they will need an amount of exp points equivalent to their level cap to be able to level up.  
  
**Adding Exp**  
Since characters need exp to level up, they need a way to get exp. In general, this can be done through actions performed with the character, or when a spell is placed on them. Just to make it no super easy at first, the player can only perform 1 action per time period, and cast 1 spell per day. Each action, depending on the type adds a different amount of exp, this will be determined upon further development, but generally, level 1 actions result in 1 point, level 2 actions are 2 points, level 3 actions are 3 points. After level 3 any actions are still only 3 points. Casting the spell results in 5 points, since these are usually more limited than the actions a user can do in a day.  
  
**Outfits**  
Characters added to the progression system generally have a set of outfits, and these outfits correspond with their given level, that is 0 - 5. Level 0 outfit is their default outfit, and generally, level 1 is the same outfit. Their level outfits will be determined upon asset creation, but as a rule of thumb, level 3 outfits are revealing but still technically socially acceptable. Level 4 and 5 outfits lean to the more extreme sides. This is just a rule of thumb and not absolute, some characters will violate this standard.   
  
Along with the character images for these outfits, they will also need the corresponding sprite to go with it. Generally these will be included in the same sprite sheet as their base sprite. The top left sprite set is their default, the next one to the right is level 1, then level 2, then level 3, and the first set of the second row is level 4, and so on. There IS a functionality included with the progression that allows the user to change the base sprite sheet, this may be used to extend a characters potential outfits and states in the future.  
  
**States**  
States refer to the state of the outfit. There are currently 3 planned states, default/wet/white. These states won't be reflected in the sprites, but will be reflected in the outfits. There is a functionality that allows more states to be added later on as well. This will allow certain characters to have states that other characters may not. Depending on the state, this may or may not change the base sprite set used for the character, i have not decided.   
  
If for instance, I want to do 'demon transformation' or something, i can have the same outfits but a different base color on a different sprite sheet. If this is the case, special care must be taken when making the mod, or when saving assets. Either the assets will be saved like so:  
```
img/picture/characterName_default/outfit/state/number.png
img/picture/characterName_otherState/outfit/state/number.png
```  
  
Or a split will be made when the plugin calls $gameMessage.faceName() to extract just the character name and nothing else.  
However, this idea of a base state change may need even more revisions, since the other states can lay on top of the changed base.  
This will be explored further later.  
  
  
**Character Sprites**  
  
The Progression System includes a feature to change the character sprites when their outfits are updated. There is ALSO a feature to change their base sprite set.  
  
When changing an outfit, the index of the outfit in the outfits array corresponds to the index of the outfit on the characters spritesheet. For instance, the default outfit is at index 0 in the array, and therefore index 0 of the sprite sheet should reflect this outfit. If you have level outfits, then 'Level 1' is index 1, and thus the Level 1 sprite is index 1 on the sprite sheet.  When the outfit is change, the sprites are updated.  
  
If you want to change the characters 'base' or associated sprite sheet, you should have another spritesheet with just as many sprite sets on it, but visually modified to your parameters. The base sheet can be changed through 'setActorSpriteName' which will change the save spritesheet name to whatever you passed to it. This value is used when updating sprites, and message busts if the mod is activated.  
  
If the character is in your party, their sprite will be updated without an issue. However, if you have events that use a characters sprite, you will have to fill in the notes section of that event with the corresponding values: pageNumber_actorId, for every page in that event. This is a comma separated list, and the pageNumber and actorId values are numbers separated by '_'. The pages start at 0, so the for first page with actor_id = 2, you would enter in 0_2, and if there was a second page with the same character, then the entire entry would be 0_2,1_2.
Final Notes: The MC will receive their own progression system. While it is a progression system, it will be independent of this progression system.  
  
  
### Character Busts  
  
Many people are familiar with 'Galvs_MessageBustsMZ'. It works by using the 'Face' file name of the message window, and pulling up a picture from img/pictures/faceName_faceIndex.png  
  
The Message Bust Mod implemented with this game keeps this functionality, but also includes bust images that correspond to an actors outfit.  
To have this mod work, you will NEED the Setanta Progression System.  
  
For characters **NOT** in the progression system, or characters that are, but have not been added yet, make sure you have the normal set of images to comply with Galv's Message Busts.
  
The first thing you need to do, is fill in the 'Actors' param of the plug-in with all of the actors in your progression system. Ensure they are in order according to their respective actor_id's. Fill in the first element with 'none'. It must be a comma separated list with no spaces. The actors name may have a space between names, but not before or after the name as a whole. e.g. "none,Reid,Priscilla,Marv,Mara Kahn".  
  
This plug-in works by grabbing the Characters assigned 'Face' sheet to build the file path. This allows you to change the characters face image, if say you change their 'base' to another value. For example, you have Reid's Face file as Reid_Base, but you want to change it to Reid_Dark, all you have to do is reassign Reids face image elsewhere. This plugin will automatically pick that value up. Then, this plug-in uses the progression system to access the actors Outfit and their State.  
  
For Each outfit you add to a character, and the level outfits, if they are enabled, you must have the directories for them in img/pictures.  
Example:  
Say you have the following:  
```
reid.outfits == ['default', 'level 1', 'level 2', 'level 3']  
reid.states == ['default', 'damaged']  
```  
Then in images, you must have the following:  
```
img/pictures/reid/default/default/[1..6].png
                         /damaged/[1..6].png
                 /level 1/default/[1..6].png
                         /damaged/[1..6].png
                 /level 2/default/[1..6].png
                         /damaged/[1..6].png
                 /level 3/default/[1..6].png
                         /damaged/[1..6].png
```
  
If you are using the Auto-updating sprites addition to the plug-in, you should also have the following spritesheet set as the actors sprite: ```reid.png```  
  
If you have different bases, like mentioned above, rename the directories above like so:  
Say you have reid_base, and reid_dark, then you will need:  
```
img/pictures/reid_base/default/default/[1..6].png
                              /damaged/[1..6].png
...
img/pictures/reid_dark/default/default/[1..6].png
                              /damaged/[1..6].png  
```  
  
And the corresponding sprite sheets: ```reid_base.png``` and ```reid_dark.png```  
If is recommended to use a hypen to split the actor name from the secondary label, e.g. reid-base or reid-dark, however underscores should still work fine.  
  
**IFF YOU ADD AN OUTFIT VIA THE ADD OUTFIT COMMAND, MAKE SURE YOU HAVE IT INCLUDED IN YOUR BUST FILE SYSTEM**


### VN Choices  
  
The VN choices mechanic allows you to display multiple choices in the same manner a VN would allow. That is, a list in the center of the screen, in opposition to a list on either side of the screen. Galv's VN choices combined with HIMEs disabled/hidden choice plug-ins allows you to display choices in the center of the screen, and either hide and disable choices that the player hasn't unlocked yet.  
  
**Choice Colors**  
By turning the Galv's VN Choice plug-in mod on, it is automatically applied to any choice windows in the game. When defining choices, you can specify what background the choice has by using \b[x] before the choice label. The plug-in uses the 'x' value to determine which background the choice should have. Reference the VNChoices.png in the img/system folder for colors.  
  
**Modifying Choices**  
HIME's plug-ins allow the choices to be modified when they are displayed, but either plugin command, or script call. In general, some condition will have to be met, or not met, for choices to be affected. For example, suppose the player has three choices, but they won't be able to choose the 3rd choice if the character with actor_id 2 isnt level 3, then to disable it, you would pass the condition $gameSystem._progressionSystem.getActorLevel(2) != 3 to the function as the condition. I am currently unaware if this can be used with variables in the script call, so for now, use actual values on the RHS of the relation.  
  
  
### Preferences  
  
An in-game menu was provided to give the player a choice of preferences they would like to see, or not see. In game this is done through a Main Menu button for 'Preferences'. This menu is similar to the 'Options' menu, and is in fact based off of it. However, instead of volume and text speed etc, this menu specifically provides 'ON/OFF' or boolean values that map to switches. The Preference Label, value, and switch number are all determined by the plug-in parameters.  
  
When the Preference menu is loaded, the player will be able to select an option and press enter, or either arrow button to enable or disable that preference.  

  
### Day and Time  
  
Since many characters locations will change based on the Day and/or Time of Day, there is an instituted Day/Time system. This system allows the user to track what day of week it is, as well as the Month, Year, and Period of Day. The plug-in allows connected Switches, Variables, and Screen Tints, and Common Event Numbers. This plug-in will also work with the Gab Messages plug-in, and a Message format is provided in the parameters to define the message output.
  
**Switches**  
These switches dictate what time of day is active. For this project there are 5 times of day:  
* Morning
* Noon
* Afternoon
* Evening
* Night  
All the switches specified correspond to these.  
  
**Variables**  
The variables supplied allow the user to specify the Time of Day, Day, Month, and Year values. There are Two additional Variables that can be specified as well, and those are for the Day Name, e.g. Monday Tuesday etc, and the Month Name e.g. January February etc.  
  
**Screen Tints**  
This plug-in allows the user to specify any screen tints that should happen per time of day. These are usually formatted as:   
delayTime_redValue_blueValue_greenValue_greyValue. You must provide as many of these as you provide times of day. In this case, five are provided with the game  
  
**Common Events**  
Since this game will set 'location switches' for the characters at certain times, it was decided to allow this plug-in to execute some Common events based on what is happening. The Common Events you can specify for are 'Advance Period', 'Advance Day', 'Advance Month', and 'Advance Year'.  
If you have Events that occur when a certain period is reached, you can add them to the Common Event for Advance Period under a Conditional.  
  
  
**Accessing Data outside Variables/Switches**  
If you want to access a data member of this system without using game variables or switches, then use the following:  
```js
$gameSystem._dayTime._tod
$gameSystem._dayTime._day
$gameSystem._dayTime.getDayName();
$gameSystem._dayTime._month
$gameSystem._dayTime._year
$gameSystem._dayTime._stringYear
```

### Powers  
  
The powers mechanic will work by use of system switches, variables, and common events. By default, when a power unlocks, the corresponding system switch will be set to true. If the power requires some event to happen, when the power is used, a corresponding common event will be called. For instance, time stop will cause the screen to be forcibly tinted a yellowish grey color, and all the sprites will stop moving. The common event will set a switch (time stopped), and set the tint. Then, when time is resumed, the switch (time stopped) will be unset, and the tint will be reset using $gameSystem._dayTime.updateEffects(). 
  
During the first portion of the game, the amount of powers used per day will be limited. With each corrupted person, this number will grow. It will cap at 10 until Nemain and Badb give you some power. Then this will be doubled to 20. Once Nemain and Badb have been captured, this will be set to -1. Doing so should allow infinite powers usage.
