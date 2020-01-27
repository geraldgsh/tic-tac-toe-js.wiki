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