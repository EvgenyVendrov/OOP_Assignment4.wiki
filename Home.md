Welcome to the OOP_Assignment4 wiki!                                                                                          
The fourth and last assignment in Ariel uni opp course.                                                                     
This program is an implementation of a packman game using gps coords over a map(satellite picture of ariel uni).              
In this game there are packman "robots" who compete with you over the fruits and try to eat them, ghost chasing you and black boxes used as obstacles.                                                                                                      
There are 2 end-game conditions: **1)** Time runs out. **2)** All of the fruits were eaten.                                           
 **Game rules:**                                                                                                              
Once the game is over the time left is added to your score.                                                                
If a ghost catches you you lose 20 points.                                                                                  
If you collide with a black box you lose one point.                                                                         
If you "eat" a packman or a fruit you gain one point.                                                                      
                                                                  
This program uses Ex4_v02.jar as a "server" to get all of the information about the movement of the packmen and ghosts, it also makes all of the calculations for the score. The only class from the jar needed to run the game is the "Play" class.   
You can move the player by giving it an azimuth and if will move it one "step" (step size is defined in the jar) towards that direction, after giving the player its direction the server will move the packmen robots and ghost one step as well.   
The information about the positioning of the game objects is given as an arraylist of strings which our program parses and converts to actual java objects in the "StringToGame" class.                                                               
You can either play the game yourself by clicking "Start playing" in the GUI's menu or let the game run itself by clicking  
"Run Algorithm".                                                                                                              
**System structure:**
![uml1](https://user-images.githubusercontent.com/44902361/51073792-d5ca3500-167e-11e9-9ad2-9d6a9a2c334e.jpg)
![uml2](https://user-images.githubusercontent.com/44902361/51073839-99e39f80-167f-11e9-9453-94a13b45de45.PNG)
In the first picture you can see the GUI's structure and the classes it uses to display the game.                                         
My_Frame class is the main class of the GUI, holding all of the different components, it uses the MenuAction class, where all of the updates actually happen. In the second picture you can see how we hold the information about the game using the "Positions" class.                                                                                                         
To start playing you'll need to run "EntyPoint" class which is the only main containing class. After running it the following GUI will open:                                                                                            
![gui](https://user-images.githubusercontent.com/44902361/51075055-0ca84700-168f-11e9-956b-16f44adbf748.PNG)
First, you'll need to click "load game from csv" and chose a map from the data folder.                                      
Then if you chose to play the game by yourself, after you loaded a map, you need to click on the map to place the "player" which you'll control. After that you'll need to click "start playing" in the menu and you're ready to go. Once everything is setup you can click on any point on the map and the player will move one in this direction and the whole game will update. It should look like that: 
![capture](https://user-images.githubusercontent.com/44902361/51075235-82151700-1691-11e9-815a-efd3ab967bc0.PNG)            
You can see the black boxes, the player is the orange packman and the white packman is the robot packman.                   
If you want to let the game play itself, instead of clicking "Start playing", choose the "Run Algorithm" option.           
Once the game is finished, your score is sent to a data base (you can view it [here](https://liad.cloud/) ) and the score is compared to the whole data base and your % of the top is printed.                                                       
**About the algorithm:**                                                                                                   
We knew that we needed a way to navigate around the obstacles for that we needed a few basic things:                       
**1)** We needed to create some sort of a graph to navigate through, for that we need to decide what points on the map should be used as "nodes" on the graph. We decided the corner point of every black box to know how to move around them and the obviously the fruits as well. Graph_v011.jar is used for the graph.                                                     
**2)** We needed to know if you can get from one point to another in a straight line (no black box in between)                                   
**3)** We then needed to somehow calculate the shortest path to each fruit, Graph_v011.jar also has an implementation of Dijkstra's algorithm which is perfect for that problem, so we used it. [See Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)                                                                      
**4)** We then needed to decide what fruit should we send the player, due to time shortage we decided we'll send the player to the closest fruit (calculated by Dijkstra). if the fruit is eaten by a packman robot while the player is walking to it, it will chose a new fruit. Sadly we didn't have the time to optimize this algorithm any further.                    


