Welcome to the tic-tac-toe-js wiki!

## Constants (arrays)

winningCombinations

blankBoard

1. winningCombinations array for getWinner function to access to check for winning combination
2. blankBoard array for reset function to end and restart game.

## app's state (variables)

gameBoard

turn

win

1. Stores players cell sellections

2. Store("remember") which player's turn

3. Win state?


## cached element references

squares

1. Cached? References? huh?

## eventlisteners

handleTurn

init

1. Switch player's turn after previous player made selection

2. Clear/reset gameboard

## functions

getWinner

handleTurn

init

renderScore

1. Once player's selection hits one of the elements in winningCombinations, declare winner

2. Switch turns between 'X' and 'O'.

3. Render squares?

4. Display player name, score and wins

```bash
├── gameBoard
|   ├── blankBoard
|   ├── winningCombinations
|   └── clearGameBoard
|
├── gamePlay
|   ├── newGame
|   ├── playerAssignments
|   ├── checkMove
|   └── checkWin
|       ├── announceWinner
|       └── checkDraw
```
clearGameBoard, set board to blank

playerAssignments, takes the players names and assign it respectively,
as well as the marks

clearScoreBoard, set score board to blank

checkMove, check for a valid move and store it in the blank array

checkWin, check if any of the winning combinations has been already played
	- announceWinner, a function that displays the winner name
	- checkDraw, a function that checks and displays draw messages

newGame, a function that sets everything to blank (player names, scores, marks...)





