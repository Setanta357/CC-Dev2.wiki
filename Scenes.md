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
  
In general, a scene will contain sets of images that will be displayed in sequence, repeatedly, to emulate a type of animation. Then, over the top of those images, a dialogue window will appear denoting what each character is saying. The groups of images that will be repeated will be loaded in tandem with the lines of dialogue that go with them.  
  
The images, and dialogues for a scene will be represented and saved in a json file. The file will have the format as below:  
```js  
{
    actor_id: actor_id,
    level_1 : { 
                images: [
                          [ 'img1.png', 'img2.png', 'img3.png', 'img4.png'],
                          [ 'img5.png', 'img6.png', 'img7.png', 'img8.png']
                        ],
               dialogue: [
                           ['\n[2]Ipsum Lorem', '\n[3]consectetur adipiscing elit', '\n[2]Morbi placerat ligula'],
                           ['\n[3]vel vulputate neque', '\n[3]Pellentesque rutrum ']
                         ],
    },
    level_2 : { 
                images: [
                          [ 'img1.png', 'img2.png', 'img3.png', 'img4.png'],
                          [ 'img5.png', 'img6.png', 'img7.png', 'img8.png']
                        ],
               dialogue: [
                           ['\n[2]Ipsum Lorem', '\n[3]consectetur adipiscing elit', '\n[2]Morbi placerat ligula'],
                           ['\n[3]vel vulputate neque', '\n[3]Pellentesque rutrum ']
                         ],
    },
    level_3 : { 
                images: [
                          [ 'img1.png', 'img2.png', 'img3.png', 'img4.png'],
                          [ 'img5.png', 'img6.png', 'img7.png', 'img8.png']
                        ],
               dialogue: [
                           ['\n[2]Ipsum Lorem', '\n[3]consectetur adipiscing elit', '\n[2]Morbi placerat ligula'],
                           ['\n[3]vel vulputate neque', '\n[3]Pellentesque rutrum ']
                         ],
    },
    
}
```  
  
Depending on the level of the character involved, the corresponding level entry will be chosen. Each set of images in images corresponds to a set of lines in dialogue. While the current dialogue set is active, the images will cycle. When the dialogue set increments to the next one, so will the images. By default, if there are more dialogue sets than image sets, once the dialogue set is further than the images, the image displayed will be the last one from the last set of images.  
   
The break down by level not only allows different dialogues, but also re-creation of scenes to use the right outfit. Later, some of the scenes may be re-done to also include the 'preg' option.  
  
The Scene helper will extract the \n[d] elements from the dialogue and use them to create the name window for the dialogue window. Any dialogue after the initial \n[d] will be replaced by inbuilt text translator from the system. 
  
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

