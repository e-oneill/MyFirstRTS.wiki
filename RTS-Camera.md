# Overview
For this game, my goal is to implement a Total War style RTS camera, with keyboard and mouse navigation, the ability to zoom in down close to the action and smooth camera movement using interpolation. 

Most of the code for this system is executed on the [Player Pawn](https://github.com/e-oneill/MyFirstRTS/blob/master/Source/MyFirstRTS/Private/RTSPlayerPawn.cpp). It has two parts for each interaction: a user input sets a desired end result for the camera, and then the tick function interpolates the movement smoothly to that final position.