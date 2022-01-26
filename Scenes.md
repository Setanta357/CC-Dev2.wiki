# Scenes

This page is designed to hold the format, and description of all scenes in the game. They are separated by Character, and done this way so as to not over crowd the Characters page.

## Contents 
* [Format](#scene-format)  
* [Prologue](#prologue)
* [Badb](#badb)  
* [Christine](#christine)  
* [Damien](#damien)
* [Dorothy](#dorothy)
* [Freya](#freya)
* [Gaby](#gaby)
* [Jenny](#jenny)
* [Jessica](#jessica)
* [Lisa](#lisa)
* [Maria](#maria)
* [Morrigan](#morrigan)
* [Nemain](#nemain)
* [Rosaline](#rosaline)
* [Rose](#rose)
* [Teresa](#teresa)

## Scene Format  
  
The currently proposed design for a scene, is a js based 'scene helper' that will play a scene using code.  
  
The scenes are built using a json file, and a set of images. The json file will be saved in data/scenes with whatever name you want to give it. The images used for the scene will be in img/scene under whatever directory you want to call it. The "img_set_name" in the json below needs to be the name of the directory that houses the images you wish to use. All images are loaded sequentially, and looped over, therefore all files must be named with a number, e.g. 1.png, 2.png, 3.png. In the img_sets every internal array denotes the start frame and the end frame of the animation loop. The loop that gets displayed depends on which set of dialog lines is currently being read. They typically have a 1 to 1 mapping, however if there are more dialog sets than image sets, the player will pause of the last image until all the dialog is complete. The game plays in 60 FPS, so the delay value is used to determine how many frames to wait before updating to the next frame.

The images, and dialogues for a scene will be represented and saved in a json file. The file will have the format as below:  
```js  
{
    img_set_name: "img_set_name",
    img_sets: [1,12],[13,19],[20,30]],
    dialogs: [["\\n[d]...","\\n[d]..."],
              ["\\n[d]...","\\n[d]..."],
              ["\\n[d]...","\\n[d]..."]],
    delay: 5
    
}
```  
  
  
## Prologue
  
The prologue starts with the MC waking up to an alarm clock. His dog barks, and he gets out of bed. Then he shuffles his way to the shower. Fade out.  
  
Fade In, MC Walking in front of apt building, que Crows Caw. Fade Out.  
  
Fade in, he is coming into work. Bryce sprite has '!' emoji, and rushes over to MC. Bryce Berates MC, MC sprite has the '><' emoji, and then goes to desk. Fade Out.  
  
Fade in, Gaby exits the restroom and makes her way to the desk next to MC. Gaby and MC talk. Bryce sprite has '!' emoji, then Bryce yells to interrupt. Gaby has 'sweat' emoji, then apologizes and rushes to Bryce's office. MC sprite has 'sweat' emoji, then returns to work. Fade Out.  
  
Fade In. MC Walking in front of store, happily talking to himself. Cue Crow Caw. Fade Out.  
  
Fade In. MC Inside of Grocery Store. Finishes his monologue. Let the player control the character for a bit. Do not allow exit from store. MC goes to counter, open shop screen. Player has some money, but not enough for all the nice stuff in menu, just for some flowers. MC leaves store. Fade Out.  
  
Fade In. MC walking into tECHIES. The lights are low, but he hears sounds. MC has '?' emoji and investigates. MC witnesses scene between Bryce and Gaby. Towards the end, cue 'game over' music. Fade out.  
  
Fade In. MC walking in front of apts, cursing the world. MC enters apts. Fade Out.  
  
Fade In. MC walking into apt. Dog barks, and walks to the front of MC. MC says 'ok, let's go for a walk.' MC and dog leave apt. Fade out.  
  
Fade In. MC at park (North East Connection). Dog is playing in park. Couple near-by has '?' and '!' and '><' emojis. Thug says 'You B****!'. Smack effect plays and woman moves back a square. MC plays '!' emoji, and rushes over in front of man. MC and Man dialogue back and forth. After dialogue, play shoot effect. Dog plays '!' emoji and rushes over to MC. MC 'you shot me'. Fade out, play 'bark' sound.  
  
Fade In. Parallax scrolling left and up. MC in otherworld floating to center from left of screen. MC dialogue. Bird sprite enter from left, and circles the MC. Play 'caw' sound. Morrigan Dialogue. MC Dialogue. Play Darkness effect. Crow change to Morrigan sprite. MC Morrigan Dialogue. Play heat effect. Play dark effect. MC sprite to MC Pos sprite. MC Pos 'let's go'. Fade Out.  
  
Fade In. MC Pos to MC Young sprite. MC 'Where are we'. MC and MC Pos dialogue. Explore room. On Room exit, Rosaline Enter from Stairs. Rosaline Dialogue. MC, MCPos Dialogue. MC Pos and Rosaline Dialogue. Play Darkness Effect. 'Rosaline Grope Scene'. Rosaline Dialogue. Rosaline Exit down stairs. Setanta Dialogue. Start Game. 
## Badb  
## Christine  
## Damien  
## Dorothy
## Freya  
## Gaby  
## Jenny  
## Jessica  
## Lisa  
## Maria  
## Morrigan  
## Nemain  
## Rosaline  
## Rose  
## Teresa  
  
## Restroom Scenes
  
With the exception of the scene that happens during teresa's first corruption event, all restroom scenes will be available when the 'restroom' option is chosen during the morning class. These scenes will play in front of the urinals on a clear background. Currently the planned 'restroom' scenes are as follows:  
* HJ  
* BJ  
* Irrumatio  
* VJ  
* AJ  
* Urinating 
  
At lunchtime, another set of scenes will be available, these will take place in the classroom. They are as follows:
* TJ
* BJ
* VJ
* Threesomes
    * Principal
    * Rose
    * Second Teacher
    * Freya (possibly)
* Reverse NTR (Force bryce to watch)
  
The next set of scenes will take place when she is found outside of work.  
* Park BJ
* Park VJ
* Park Show (If she is corrupted enough) 
* Store HJ  
* Store VJ  
* Store Threesome (if both her and maria are corrupted)  
  
This last set revolves more around the classroom as a whole, but I will attach them to Teresa 
* Sex Ed  
    * Level 4
    * Level 5
    * Student Join
    * Other Student (not teresa, but gaby or freya probably)
* Class Urine  
* Timestop  
* Class Corrupt  
* Class Tentacles  
* Class Training (Stuff like wooden horse, restraints, machines etc)