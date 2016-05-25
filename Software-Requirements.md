###Software Requirements Specification (SRS)  


#####1. Introduction
The purpose of our game is to provide light entertainment that will amuse audiences of different ages and experiences. We believe the theme is easily relatable and will garner interest from potential users without much difficulty.  
  
######1.1 Intended Audience and Purpose  
This game is intended for the current developers and anyone who wishes to continue development in the future.  
The purpose of the document is to concatenate relevant project information into one main source. Although this document is not large enough to contain all of the details of the project design and specifications, it also serves to indicate where that information can be found.  
  
######1.2 How to use the document  
This document serves as an overview of the technical specifications of the project. Below is an index of the content.  
  
1. Introduction and intention of document  
2. Concept of Operations  
3. Behavioral Requirement  
4. Quality Requirements  
5. Fundamental Assumptions  
6. Expected Changes  
7. References  
8. Appendices  
  
######2. Concept of Operations  
This game will provide our users with their daily dose of the absurd. The premise of the game plays off the idea of being trapped in a nightmare in which you’re completely naked.    
Game play starts with the user entering their dream world and realizing they are completely without clothing. The goal is to avoid being seen by peers and colleagues while searching for items of your clothing in a multilevel map of a high school. We plan on building three levels of the game, which correspond to the three floors of the school. Your character will follow a fairly linear path and use objects such as desks to hide behind.   
  
To see our extended Concept of Operations document, please visit the wiki page. There you will be provided with a more in-depth background behind the project.  
  
######2.1 System Context  
This system will be created using the SDL2  cross-platform development library. It is used to create games, video players, and emulators and is available under the zlib license. This will be included in the installation for users, so users will not need to have SDL2 independently installed.  
The user does not need to create any kind of account to play the game. After first installation there will not be any steps besides running it.  
The game will be compatible with both the Windows and Mac OS.  
  
######2.2 System Capabilities  
•	A splash screen will act as home screen of the game. It will be intiated upon startup.  
•	In game experience will include:  
o	Window displaying level layout  
o	Written text displaying self-updating game time  
o	Written text displaying number of times player has been “seen” by NPC’s  
o	Ability to pause game. This initiate a pause screen that is visible until the game is restarted.  
o	Winning screen for when player beats level.  
  
######3. Behavioral Requirements  
######3.1 System Inputs and Outputs  
3.1.1 Inputs  
_Space Bar_: Allows user to begin game-play  
_Q_: Allows user to quit game and close window  
_P_: Allows user to pause game play  
_Up_: Allows user to move character towards the top of the game screen  
_Down_: Allows user to move character towards the bottom of the game screen  
_Left_: Allows user to move character towards the left of the game screen  
_Right_: Allows user to move character towards the right of the game screen  
  
######3.1.2 Outputs  
_Main game screen_: Updates each frame with new status of NPC and main player animation, as well as any collison detection with characters, walls, or items.   
_Character Movement_: Updated each frame to reflect the user directional input.  
_Pause Screen_: Appears in place of main game window when game is in a paused state to signify state to user.  
_Winning Screen_: Appears in place of main game window when user has beaten the level to signify the game is over.  
_Game time_: Appears in upper corner of main game window and is refreshed each frame to reflect the total game play time for that level.  
_Times Seen_: Appears in upper corner of main game window and is refreshed each frame to reflect the total number of times the player has been “seen” so far in current game play.  
  
######3.2 Detailed Output Behavior  
Use Case Models  
  
   
  
   
  
######4. Quality Requirements  
Consistent Game Play  
  
Intuitive Design  
  
Challenging and Interesting  
  
######6. Fundamental Assumptions  
We assume that there will be no changes to the SDL2 development library. We also assume the user has basic familiarity with either the Windows or Mac OS.   
Other assumptions are that the user has played a video game before and is familiar enough to infer the basic goals in a maze style sneaking game from limited instruction.  
  
######7. Expected Changes  
We expect:  
•	The list of features to fluctuate throughout development. These will depend on the difficulty of implementation, time taken to create any relevant art, and time remaining before the project deadline.  
•	Art to change, with new art being developed and old art being revised.  
•	Level design to change as we create new features and experiment to see what is engaging and what is not.  
•	There may be addtions of new levels later in the project timeline, or by future developers looking to expand the game.  
•	Documentation will change as more features are added and redacted, or if future developers continue work after the project deadline.  
  
######8. Appendices  
######8.1 Definitions and Acronyms  
8.1.1 Definitions  
		  
		Sprite: A two-dimensional independent object that represents things like an item or person  

        	Isometric: A method of visually representing three-dimensional objects in two-dimensions.  

		Frame: An image that is temporarily displayed in the game window, and is updated at least 24 times per second, usually more  with current technology.  

		zlib license: Quoted from http://www.gzip.org/zlib/zlib_license.html:  
        	This software is provided 'as-is', without any express or implied warranty. Permission is granted to anyone to use this software for any purpose, including commercial applications, and to alter it and redistribute it freely, subject to the following restrictions:  
                1. The origin of this software must not be misrepresented; you must not
     claim that you wrote the original software. If you use this software
     in a product, an acknowledgment in the product documentation would be
     appreciated but is not required.  
               2. Altered source versions must be plainly marked as such, and must not be
     misrepresented as being the original software.  
               3. This notice may not be removed or altered from any source distribution.  

8.1.2 Acronyms  
  
		SDL2 : Simple DirectMedia Layer, version 2  
		NPC: Non Player Character  