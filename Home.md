Welcome to this project's wiki.
In this project we are programming a client to play a "game" with a given server(Ex4_Sercer_v0.0)

We connect to the server to start the game. after we start a scalable screen appears with a graph on it with nodes and edges, and circles on some of it's nodes that are 'agents'.

This client will 'play a game'. We are given a number of agents and a graph. The agents can only move on the graph. On the edges of the graph there are 'pokemon', which the agents need to collect to earn points. We move the agents at maximum 10 times per seconds. When the agent is near a pokemon(near it on meaning on the same edge and close to one another), the pokemon will be 'caught', the points of the agent will rise accordingly with the value of the pokemon, and a new pokemon will appear on the edges of the graph. 

A pokemon will appear on a edge between two nodes, but because this graph is directional, an agent need to move on a specific edge connecting between the two nodes, in which the pokemon is staying in. Pokemon in the color blue are on an edge that the node source id is higher than the node destination id, and the opposite is true for the yellow pokemon. 

The server has 16 cases of play, numbered 0 - 15. Some cases use the same graph, while some have the same number of agents.
There are 4 graphs, and a maximum of 3 agents. We ran the server by the command <java -jar Ex4_Server_v0.0.jar n> with n being a number between 0 and 15.

the sreen will show during the game the overall points of the agents, how much times the agents moved, and how much time is left in milliseconds.

In the upper right side there is a stop button, that will stop the game midway if pressed.

at the end of the game, the server print a json file containing information on your 'run'. a 'score'.
the file contains a grade(overall points), number of agents moves during the game, the graph used and more.

here are our scores for every level: 

level 0:

{"GameServer":{"pokemons":1,"is_logged_in":false,"moves":297,"grade":147,"game_level":0,"max_user_level":-1,"id":0,"graph":"data/A0","agents":1}}					

level 1:

{"GameServer":{"pokemons":2,"is_logged_in":false,"moves":596,"grade":521,"game_level":1,"max_user_level":-1,"id":0,"graph":"data/A0","agents":1}}

level 2:

{"GameServer":{"pokemons":3,"is_logged_in":false,"moves":298,"grade":349,"game_level":2,"max_user_level":-1,"id":0,"graph":"data/A0","agents":1}}

level 3:

{"GameServer":{"pokemons":4,"is_logged_in":false,"moves":596,"grade":511,"game_level":3,"max_user_level":-1,"id":0,"graph":"data/A0","agents":1}}

level 4:

{"GameServer":{"pokemons":5,"is_logged_in":false,"moves":298,"grade":289,"game_level":4,"max_user_level":-1,"id":0,"graph":"data/A1","agents":1}}

level 5:

{"GameServer":{"pokemons":6,"is_logged_in":false,"moves":596,"grade":761,"game_level":5,"max_user_level":-1,"id":0,"graph":"data/A1","agents":1}}

level 6:

{"GameServer":{"pokemons":1,"is_logged_in":false,"moves":298,"grade":85,"game_level":6,"max_user_level":-1,"id":0,"graph":"data/A1","agents":1}}

level 7:

{"GameServer":{"pokemons":2,"is_logged_in":false,"moves":596,"grade":387,"game_level":7,"max_user_level":-1,"id":0,"graph":"data/A1","agents":1}}

level 8:

{"GameServer":{"pokemons":3,"is_logged_in":false,"moves":298,"grade":130,"game_level":8,"max_user_level":-1,"id":0,"graph":"data/A2","agents":1}}

level 9:

{"GameServer":{"pokemons":4,"is_logged_in":false,"moves":596,"grade":511,"game_level":9,"max_user_level":-1,"id":0,"graph":"data/A2","agents":1}}

level 10:

{"GameServer":{"pokemons":5,"is_logged_in":false,"moves":298,"grade":198,"game_level":10,"max_user_level":-1,"id":0,"graph":"data/A2","agents":1}}

level 11:

{"GameServer":{"pokemons":6,"is_logged_in":false,"moves":596,"grade":1196,"game_level":11,"max_user_level":-1,"id":0,"graph":"data/A2","agents":3}} - id = 2, 26, 13

level 12:

{"GameServer":{"pokemons":1,"is_logged_in":false,"moves":298,"grade":40,"game_level":12,"max_user_level":-1,"id":0,"graph":"data/A3","agents":1}}

level 13:

{"GameServer":{"pokemons":2,"is_logged_in":false,"moves":596,"grade":269,"game_level":13,"max_user_level":-1,"id":0,"graph":"data/A3","agents":2}}

level 14:

{"GameServer":{"pokemons":3,"is_logged_in":false,"moves":298,"grade":201,"game_level":14,"max_user_level":-1,"id":0,"graph":"data/A3","agents":3}} - id = 1, 35, 10

level 15:

{"GameServer":{"pokemons":4,"is_logged_in":false,"moves":596,"grade":310,"game_level":15,"max_user_level":-1,"id":0,"graph":"data/A3","agents":1}}


Here are some images of the game:

level 2:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/2.PNG)


level 5:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/5.PNG)

level 11:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/11.PNG)

level 13:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/13.PNG)

level 14:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/14.PNG)

level 15:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/15.PNG)


It is easy to see that levels 13,14 and 15 use the same graph, but each has a different number of agents. Also, level 5 has 1 agent while level 11 has 3. the cases are quite varied.

here are short videos as examples of the game.

 one agent:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/one%20agent%20gif.gif)


two agents:

![](https://github.com/Alon-Elisha/Ex4-oop/blob/master/images/two%20agents%20gif.gif)





