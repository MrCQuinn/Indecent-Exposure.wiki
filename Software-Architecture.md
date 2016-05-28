**Contents**
Overview
Component Details and Description
Visualization Graph

**Overview**
Our project is coded entirely in C++ with the help of SDL Libraries to help render a window. We used the following libraries: SDL2, SDL2_image, and SDL2_ttf libraries. We focused on keeping our code very object oriented, creating a dynamic platform full of tools for further development. The bulk of our hardcoding is in our Main object's GameLoop function, which serves as a place to initialize and modify our objects. Aside from constructors, all code is run conditionally in a while loop that we capped at 60 frames per second.


**Components**

**main_function**
This is where everything starts. Our main function contains one instance of our Main object and calls its Gameloop() function before returning 0.

**Main object**
Upon initialization, the Main object's constructor calls SDL_Init() and initializes everything SDL needs to operate. It also uses some flags to determine which while loop it will be cycling through frame by frame. The first while loop is a splash screen that renders the title screen and waits for the user to press spacebar. The second is a control screen and waits for the user to press "s". The third while loop is where levels are rendered and updated, and its flag can be changed by quitting with ESC or by winning the game. Between the second and third while loops we initialize the Environment objects and add them to the levels array. These objects are what we render and update every frame. Some other important elements exist in the Main object are our SDL_Setup and TextMessage Objects. We learned during our development that putting a cap on our frame rate in order to keep our while loop from using too much CPU. We achieved this by putting the thread to sleep if a 60th of a second had not passed since the while loop started. This caps the game's frame rate at 60 FPS.

**SDL_Setup**
We developed the SDL_Setup object by following tutorials on LazyFoo.net. An important aspect of SDL_Setup is the ability to listen for events. This is useful for catching keyboard input which is how the user controls the game. Another important piece is its rendering ability, which handles the rendering of the window and drawing our sprites to the screen every frame.

**Text_Message**
This is another object we developed using tutorials on LazyFoo. It utilizes the SDL2_ttf library and a .ttf file to render text to the screen. It's used to display the number of times the character was seen and to display a game timer.

**Sprite**
Sprite is the last object developed using LazyFoo tutorials. It is an object that encapsulates our images. It is responsible for the animation of our images. Any object in the game that gets drawn to the screen contains a Sprite object and uses its Draw() function to be rendered. It is also used to keep track of X and Y coordinates as well as Height and Width properties.

**Environment**
The Environment object is used to keep track of everything that is on the screen currently. We defined two different environment objects for level 1 and level 2, but we tried to keep everything as dynamic as possible for further development. There are a couple important pieces to Environment. The first is an instance of the character object, which is the users character to control. The other important pieces are the WallList, used to draw the level; the NPC list, used to keep track of the Non-Player Characters; and the ItemList, which is used to keep track of the clothing items needed to be picked up. There is also a 2d array of booleans that exists in the background and contains every pixel on the screen. If the pixel is marked as false it is a walkable space. The array is used for contact detection with the player.

**Character**
The character class contains the naked sprite and is controlled by the arrow keys. It checks with the environment every frame and if it isSeen() by an NPC then its position is set to its original X and Y coordinates.

**Wall**
The wall contains a sprite and an attribute to determine its relationship to the character. This way, it can be determined if the wall should be drawn on top of the character or if the character should be drawn on top of the wall. This class was originally used for contact detection but we decided to implement the 2d array instead because it was necessary for our Line-Of-Sight algorithm.

**NPC**
Our NPC class is very similar to our character class except that the NPCs move on their own (and are clothed). They get called on to see if the character is in their line-of-sight. Their move function is direction-based and if they are a given distance from where they last changed direction than a direction-switch is made. 

**Items**
Our items class contains a sprite and listens for collision with the character sprite. If collision is made the item is picked up and is no longer drawn to the screen. All items need to be picked up to continue to the next environment.

**imports.hpp**
There are different libraries for Mac and PC computers so this header file allows us to switch between the two with ease. Instead of importing the libraries to each file we simply import imports and edit the file accordingly. 

**Point**
The Point class is used when we need to return two ints, as C/C++ doesn't let you do multiple return values. The Point source file also contains an implementation of the Bresenham line algorithm as an iterator that returns a series of Points.

**Walls**
The Environment class contains a two-dimensional array of boolean values, representing whether each pixel is part of a wall. Wall pixels are true, and non-wall pixels are false. This array is used in the collision detection and line of sight algorithms. Note that the array is separate from the actual displaying of the walls.

**Line of sight**
Every NPC checks if the player is within 45 degrees to either side of the direction they are facing. If so, it checks if the player is less than 512 pixels away from the NPC. If so, it uses the Bresenham line algorithm to "draw" a line to the player, checking every pixel to see if there's a wall in the way. If the line doesn't hit a wall before it hits the player, the player is detected.

**Collision**
The player can move 3 pixels per frame. Each frame, before the player moves, we check if there is a wall in any of the three pixels between the player and the destination. If there is no wall, the player moves. Otherwise, the player stays in the same place.