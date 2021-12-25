# Mechanics  
  
This page covers the mechanics included in the game.  
  
A mechanic is any included system in the game. This includes things like the Quest Logs, or the Day/Time systems. Look below for more information on a given mechanic.

## Table of Contents  
* [Gab Messages](#gab-messages)  
* [Quest Log](#quest-log)
* [Progression System](#progression-system)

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
```img/pictures/character_name/outfit/state/numberOfOutfit.png