# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
*The student should replace this description with a full description of the completed game* 
   
This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Map of my Zuul game
![Zuul Starting Rooms](https://github.com/DaniilsPucko/BlueJ-PartA/blob/master/app06-ZuulGame/Map.jpg)
### Item List
1. Key
2. Lab cannot be accessed without a key.
3. Card
4. Office cannot be accessed without a card.
5. Energy drink - restores 20 hp.
6. Wooden doll - currently not used in any room.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/DaniilsPucko/BlueJ-PartA/blob/master/app06-ZuulGame/game.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | East from Shop  | "Go Backyard" from shop | Enter Backyard | Entered backyard | |    
| 02 | West from Shop | "Go Warehouse" from shop | Enter Warehouse | Entered warehouse  | |    
| 03 | Wrong Direction | "Go Home" from shop | "You cannot go there." |"You cannot go there."  | |
| 03 | Enter locked location | "Go Lab" from outside | "You need a key to open this door" |"You need a key to open this door"  | Lab is locked until you have a key in your inventory |
| 04 | Unlock location | "Go Lab" from outside| "You have used a key" |"You have used a key"  | Used a key and entered a Lab. |
| 05 | Take item | "Take Energy Drink" in pub | "You drank energy drink and gained +20hp" |"You drank energy drink and gained +20hp" | Energy drink triggers affectHealth method which adds or reduces player's health |  
| 06 | Take key | "Take Key" on backyard | "You have taken a Key" |"You have taken a Key"  | |
| 07 | Take wrong item | "Take something" in shop | "No such item in this room" |"No such item in this room" | | 
| 08 | Take without item | "Take" in shop | "You have not said what to take" | "You have not said what to take" | |
| 09 | Go without place | "Go" from the shop | "You still have not typed where you want to go?" |"You still have not typed where you want to go?" | |
| 10 | Take documentation | "Take Documentation" in office| Game ends. Win! |Game ends. | Taking documentation triggers game ending. |     
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score

## Programming Issues (20 marks for 10 issues)
1. Hard to make a map with understandable navigation.
2. Huge code pieces for specific rooms, such as Lab in my game, which is opened, only when you have a key in your inventory.
3. Too many classes, which makes it harder to use methods in Game class.
4. Using an ArrayList instead of Hash-map for storing all the rooms, which makes it harder to navigate them correctly.

## Application Evaluation (10 Marks for 5 improvements)
1. Add more pickable and usable items for affecting players score.
2. Add more rooms in order to make the game harder.
3. Use a wooden doll item, which is located in the Warehouse room. - Wooden doll, is an item, which currently is not used in any room.
4. Add command words like drop, or use, to use items and drop them.
5. Adding npcs, to interact with them.