## Game
Match stick puzzle

## Dependencies
There are no external dependencies.

## Game level
* For children under 12 -> one modification (add or remove one stick)
* For people between 12-15 -> move one stick
* For people above 15 -> move 2 sticks.

## Compute score
* Score of the game is calculated how fast player pass the game. 
* If it takes under 10s the players get 1pt. 
* If it takes 1 min the player gets 0.3pt. 
* If it takes between 10s and 60 s -> f(t) = -0.014t + 1.14
* After one minute -> 0 ptk

## Planning changes in scenario
* I want to add the functionality of moving stick (1 or 2). 
* When refreshing the sticks position do not refresh time. 
* Add more sitck puzzles.

## Planning changes in styling. 
* Delete unnecesary graphics
* Improve the buttons and modal.

## Instruction
Depends on the level: 
* Add 1 stick
* Add 2 sticks
* Remove 1 stick
* Remove 2 sticks
* Move 1 stick
* Move 2 sticks