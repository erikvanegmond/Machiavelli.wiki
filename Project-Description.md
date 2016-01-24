Machiavelli is a game by 999 games which is known outside the Netherlands as Citadels. The goal of this project is to be able to play this game from digital devices. 

>We want to develop a workflow and/or framework to quickly create game-logic. 

Machiavelli: a game where players try to increase the size of their city by building 8 buildings with the greatest value possible. To achieve this they will take on the roll of a different character each round and deviously take use of its advantages.

To provide the game to multiple devices, or at least plan for it, we will create a gamecontroller server which can communicated with through an API. Authorization, game state, and game logic will all be handled by this controller. Communication will be through a HTTP with RESTfull influences.