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
    images: [
        [ 'img1.png', 'img2.png', 'img3.png', 'img4.png']
        [ 'img5.png', 'img6.png', 'img7.png', 'img8.png']
    ],
    dialogues: [
        ['\n[2]Ipsum Lorem', '\n[3]consectetur adipiscing elit', '\n[2]Morbi placerat ligula']
        ['\n[3]vel vulputate neque', '\n[3]Pellentesque rutrum ']
    ],
}
```  
  
If there is no image set to go with the corresponding dialog, by default it will pause the image on the last image of the last image set. 

The Scene helper will extract the \n[d] elements from the dialogue and use them to create the name window for the dialogue window. Any dialogue after the initial \n[d] will be replaced by inbuilt text translator from the system. 

## Prologue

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

