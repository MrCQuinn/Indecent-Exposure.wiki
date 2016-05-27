###Project Plan  
#####1. Purpose and Audience  
This document is intended mainly for developers of the Indecent Exposure game. Anyone who is interested in the development of the game may also find this to be an interesting document.   
The document serves as a way to synthesize the team plans and keep the team on track for the deadline. Team members can review their role and check to make sure we are dealing with risks as we expected to, and if we mispredicted something in our initial planing stages.  

#####2. Team Roles
Team members will consult with others when needed and support will be offered   
   
Role | Team Member | Responsibilities
--- | --- | ---
Architect | Charlie Quinn | Module, process structures, Software Architecture, Module Interface Specifications   
Main Development | Alex Brandenfels | Module implementation  
Main Development | Charlie Quinn | Module implementation  
Game Artist | Portia Seater | Sprite Creation  
Tester & Integrater | Alex Brandenfels | Module Tests, Test Plan, Use Cases  
Level Design | Portia Seater and all members | Layouts, Item and NPC placement
Documentation | Portia Seater | ConOps, Project Plan, Software Requirements

#####3. Risks and Mitigation
  
Risks | Description | Mitigation  
--- | --- | ---  
Project is not completed by deadline | The project is incomplete due to poor adjustment of the schedule or key features are missing | We will be minimizing this risk by striving to maintain a MVP. This will keep us secure in the fact that even though we may not achieve all of the functionalities we had originally planned on, we will at least have a working deliverable by the deadline.  
Creating a program that’s fun for users | Our program turns out to be overly simplified or is not as funny as we had envisioned | We will design with game difficulty in mind, and take from our own experiences playing games what is and is not fun. We will have test users run through our game and take their feedback into account.  
Successfully implementing collision detection | Character incorrectly move through walls, objects, or other character |  We will treat this problem as the bulk of the programming and logic of the project, and focus our efforts on this problem early on.
Successfully implementing line of sight detection | The main character isn't detected by NPC's, making the game useless |  We will create a very basic line of sight detection method early in the development process, and then expand on it if we have time later in production.  
Not having enough time to complete features | All of the features we had expected to implement aren't present | We will priortize features that are vital to game play over others that more of reach goals. This will enable us to have the solid foundation of a MVP that we can continue to build off of as we have time. If there is time for extra features, we will start by working on ones we know will take less time to create.    
Not having enough time to create all of the levels | There are not as many levels as we originally expected | We will make as many as we are able to in the time given, and if we don’t meet our goal we will increase the difficulty of an existing level to create at least a bit of more game play for the user.  
  
#####4. Project Background
The goal we hold for our final product is to create a game that is both entertaining and easy to play. The “naked nightmare” dream is one that we find to be easily relatable, and believe will be the perfect fit for the type of game we have set out to create. The idea allows for expansion with new features and added complexity. One of our team members has previous experience with SDL2 and will be able to provide the rest of us with a jumping off point. All of us have experience with C++, which is the language the game will be written in.  
  
For a more detailed description of the project as a whole, please visit our [Concept of Operations](https://github.com/MrCQuinn/Indecent-Exposure/wiki/Concept-of-Operations/) document.  
  
#####5. Process
We are using an agile development model during this project. We decided on this based on the short amount of time in which we have to complete the game, and because the the models adaptability in the face of change and unexpected risks. Not all of us have experience with writing games nor SDL2, so this method will give us a chance to make adjustments as the project progresses according to what is wokring and what is not. Because code will be shared, this method assumes personal responsibility and consistant communication. This method will give team members rapid feedback that will facilitate quick problem solving and therefore productive development.  In order to mazimize feedback we will have periodic group work sessions – along with more frequent stand-ups - for both regular updates and for when a team member is struggling with a problem that effects the work of the entire group. Working on problems such as these together will resolve them quickly and efficiently. The goal is to be able to adjust design as the project calls for, and to keep our team producing and on track for a successful finish.  
  
#####6. Mechanisms, Methods, Techniques
For team members running a Mac environment, the XCode IDE will be used for development. We will be able to write and run the game in the IDE. Team Members running a Windows environment will be using Microsoft Visual Studio. Both of these IDE’s will be used in tandem with GitHub.   
GitHub will be used to handle synchronizaiton and integration between team members. This will also be where our documentation is housed, so team members will be able to easily access any reference items they need. It will be used as our version control system, enabling us to roll-back changes that are unsuccessful or yield unpredictable results. This will also ensure that all of our work is never in danger of being lost, if a computer is either lost, broken, or stolen. Our work will also be accessible from anywhere with an internet connection if one of us needs to access their work from a different computer for any reason.   
Development of this game will be done using the SDL2 development library. The user will be able to launch the game executable and play and pause the game.  
During early brainstorming and development, the team drew from their own gaming experience and from additional research on common game development practices and themes.   
  
For a more technical description of the project, please visit our [Software Requirements](https://github.com/MrCQuinn/Indecent-Exposure/wiki/Software-Requirements/) document.  
  
#####7. Milestones
  
Successfully displaying main game window by Monday, May 9th

Art to be completed by Friday, May 13th

Collision detection present by Monday, May 16th 

Line of Sight detection present by Monday, May 16th

Final Project to be completed on Friday, May 25th

Please refer to our [Meeting Notes](https://github.com/MrCQuinn/Indecent-Exposure/wiki/Meeting-Notes/) and [Developer Logs](https://github.com/MrCQuinn/Indecent-Exposure/wiki/Developer-Logs/) for more information about the process in actuality.
   
#####8. References and Resources  
  
[Lazy Foo’ Productions](http://lazyfoo.net/tutorials/SDL/)  
  
[Piskel](http://www.piskelapp.com/)  
  
[Photoshop](http://www.adobe.com/products/photoshop.html)   
  
[GIMP](https://www.gimp.org/)  
  
[Xcode](https://developer.apple.com/xcode/)  
  
[Microsoft Visual Studios](https://www.visualstudio.com/en-us/visual-studio-homepage-vs.aspx)  
  