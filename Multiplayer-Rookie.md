This page is directed to people who have never done networking multiplayer or those who are very new to it.  
Basic concepts will be explained, if you feel you already have a good grasp of it, please proceed to the next tutorials.

## Types of Networked Games
TinyBirdNet uses a **Client/Server** archetype, this mean that each client is connected to a single server. So if a client wants to send information to another client it will first need to send it to the server, who will redirect the information.  
While this may seem cumbersome, having a connection to each and every other client is in most cases not what you need and extremely difficult.  
For imagine that you need to make sure all clients are able to connect to each other, have their ports open, handle any connection error, etc...

A good read about different types of networked games can be found here: https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/

## How do Network?
