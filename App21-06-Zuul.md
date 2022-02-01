# App21-06: Zuul Game - Console Application


## Description (10 Marks)
*The student should write a description of their specific game, including how the game can be won or lost*     

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
*The student should replace this simple diagram to show how all the locations in the new game connect*
![MAP](https://github.com/Antaurix/BlueJ-Apps/blob/master/app216-zuul/images/map-zuul.png)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game.  
This can be reversed engineered or created from scratch before coding is completed.* 

 

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Diagram](https://github.com/Antaurix/BlueJ-Apps/blob/master/app216-zuul/images/diagram.png)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 |  Home | "Go Home" from street  | There is no exit in this direction! |  | |    
| 02 | East from Street | "Go East" from street |  You are Inside a shop: want to buy something ?.t|  | |    
| 03 | Take Item | Take swim-suit |  |  | |    
| 04 | East from shop | "Go East" from shop | There is no exit in this direction! |  |  |
| 05 | West from shop | "Go West" from shop | You are outside on the street. |  |   |
| 06 | South from shop | "Go South" from street | You are you are in the middle of the city. |  |  |
| 07 | South from City-Centre | "Go south" from CC | you see a beautiful water and a blue sky. |  |  |
| 08 | North from Beach | "Go North" from Beach | You are you are in the middle of the city. |  |  |
| 09 | East from CC | "Go East" from CC |  You are in a building with a lot of history. | | |
| 10 | Help | "Help" Command | You are lost. You are alone. You wander |  |  |
 

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)

## Programming Issues (20 marks for 10 issues)
1. Couldn't managed to fully complete the take items command.
2. The score and energy stats remain the same in all the stages of the game.
3. The items are displayed in the map locations but there's no usage for them.
4. Wasn't able to add more commands that the player could use inside the game.
5. The player inventory cannot add items using the take command.

## Application Evaluation (10 Marks for 5 improvements)
1. Adding a method that will allow a player to finish the game.
2. Adding a method that will let the player to use the items to access points on the map.
3. Decreasing the energy and score everytime the player is going from location to location and making it losing the game when the score reaches 0.
4. Adding NPC's to the game that will provide the player informations.
5. Creating a more detailed text for every part of the game.