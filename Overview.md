## Game Logic Flow

![](https://github.com/geraldgsh/tic-tac-toe-js/blob/feature/img/Flowchart.jpg?raw=true)

## Constants (arrays)

winningCombinations

blankBoard

1. winningCombinations array for getWinner function to access to check for winning combination
2. Blank board consisting of empty array for reset function to end and restart game.

## App's state (variables)

GridBoard

Turns

Wins

playerGenerator factory function

1. Stores players cell sellections

2. Store("remember") which player's turn

3. Win state

## Eventlisteners(buttons)

1. Restart Game- newRound()
2. startButton - reveal empty grid
3. endGameButton - reload()


## Functions

1. Once player's selection hits one of the elements in winningCombinations, declare winner

2. Switch turns between 'X' and 'O'.

3. Render squares?

4. Display player name, score and wins

```bash
├── playBoard()
|   ├── gridBoard
|   ├── winningCombination
|
├── gameEngine()
|   ├── scoreboard()
|   ├── newPlayer()
|   ├── checkNames()
|   ├── start()
|       └── scoreBoard()
|   ├── changePlayers()
|   ├── clearBoard()
|       ├── scoreBoard()
|       └── changePlayers()
|   ├── checkWinner()
|   ├── endGame()
|   ├── newRound()
|       ├── scoreBoard()
|       └── changePlayers()
|   ├── checkPlay()
|       ├── newRound()
|       ├── clearBoard()
|       └── changePlayers()
```

## App structure

The game will have 3 parts;

1. playBoard() module
* Stores playGrid and winninngCombinations array for gameEngine() to access.

2. playerGenerator Factory function
* Stores player properties (i.e. name, mark, number of wins, current grid selection)

3. gameEngine() module
* Host several function that works collectively as game logic. Functions will access arrays in playBoard() module