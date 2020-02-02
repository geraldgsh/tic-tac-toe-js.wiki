## 1. Module and functions

```javascript
const gameEngine = (() => {
.
.
  const scoreboard = () => {}
  const newPlayer = (player) => {}
  const checkNames = (name1, name2) => {}
  const start = () => {}
  const changePlayers = () => {};
  const clearBoard = () => {};
  const checkWinner = (arr) => {};
  const endGame = () => {};
  const newRound = () => {};
  const checkPlay = (cells, cellNum) => {};
.
.
})();
```

gameEngine module will host functions that controls game logic.

<br>
<br>
<br>
## 2. Player creation setup

```javascript
const gameEngine = (() => {
.
.
  let player1 = playerGenerator('', 'X', 0, []);
  let player2 = playerGenerator('', 'O', 0, []);
  let numPlays = 0;
  let currPlayer = player1;
.
.
})();
```

When game starts, users will be asked to input name that will be stored in playerGenerator() factory function. At every start of new game, player parameter will be defaulted as follows;
1. name: ""
2. mark: "X" (for player 1), mark: "Y" (for player 2)
3. wins: 0
4. playArr: [] for no selections

Number of turns(numPlays) will be defaulted to 0 while current player(currPlayer) is default to player1.

<br>
<br>
<br>
## 2. Scoreboard setup
```javascript
const gameEngine = (() => {
.
.
  const gameStatus = document.querySelector('.game-status');
  const setStatus = (status) => {
    gameStatus.innerHTML = '';
    gameStatus.innerHTML += status.toString();
  };
.
.
})();
```

Code above is for displaying players turn.

const gameEngine = (() => {
.
.
  setStatus('');
  const winner = document.querySelector('.winner-status');
  const setWinner = (status) => {
    winner.innerHTML = '';
    winner.innerHTML += status.toString();
  };
.
.
})();

While the second block of code is to announce winner.

```javascript
const gameEngine = (() => {
.
.
  const scoreboard = () => {
    const score = document.querySelector('.score-board');
    score.innerHTML = `
    <p>Player 'X': ${player1.name} ${player1.wins} win(s)</p>
    <p>Player 'O': ${player2.name} ${player2.wins} win(s)</p>
    `;
  };
.
.
})();
```

Function above takes in variables for player turns and displays it to front end using HTML template. 

```javascript
const gameEngine = (() => {
.
.
  const checkNames = (name1, name2) => {
    if (name1 === '' || name2 === '') {
      setStatus("Names can't be blank!");
      return false;
    }
    return true;
  };
.
.
})();
```

Followed by checkName functions to ensure that names are inputted before app reveals the playGrid.

<br>
<br>
<br>
## 3. start()

```javascript
const gameEngine = (() => {
.
.
  const start = () => {
    document.querySelector('.game-restart').style.display = 'inline-block';
    document.querySelector('.endGameButton').style.display = 'inline-block';
    const sq = document.getElementById('squares');
    newPlayer(player1);
    newPlayer(player2);
    if (checkNames(player1.name, player2.name)) {
      sq.style.display = 'grid';
    }
    scoreboard();
  };
  const startBtn = document.querySelector('.startButton');
  startBtn.addEventListener('click', start);
.
.
})();
```

Where start button is pushed function above is called. It initializes the grid to be playable by new players.

```javascript
const gameEngine = (() => {
.
.
  const start = () => {
    document.querySelector('.game-restart').style.display = 'inline-block';
    document.querySelector('.endGameButton').style.display = 'inline-block';
    const sq = document.getElementById('squares');
    newPlayer(player1);
    newPlayer(player2);
    if (checkNames(player1.name, player2.name)) {
      sq.style.display = 'grid';
    }
    scoreboard();
  };
.
.
})();
```

<br>
<br>
<br>
## 4. changePlayers()
```javascript
const gameEngine = (() => {
.
.
  const changePlayers = () => {
    if (currPlayer === player1) {
      currPlayer = player2;
    } else {
      currPlayer = player1;
    }
    setStatus(`It's ${currPlayer.name}'s turn!`);
  };
.
})();
```

changePlayers is invoked each time player makes a grid selection. It switched current player between player1 and player2 and announces player's turn

<br>
<br>
<br>
## 5. clearBoard()
```javascript
const gameEngine = (() => {
.
.
  const clearBoard = () => {
    numPlays = 0;
    playBoard.gridBoard = ['', '', '', '', '', '', '', '', ''];
    player1 = playerGenerator(player1.name, player1.mark, player1.wins, []);
    player2 = playerGenerator(player2.name, player2.mark, player2.wins, []);
    const pieces = document.querySelectorAll('.cell');
    pieces.forEach((box) => {
      box.innerHTML = '';
    });
    scoreboard();
    changePlayers();
  };
.
.
})();
```

When clearBoard i called, turns are initialized to 0. gridBoard array becomes empty. Player's properties are updated accept for playArr. Cells are cleaned out for next round. scoreBoard() and changePlayers() are called.

<br>
<br>
<br>
## 6.checkWinner(), checkPlay() & endGame
```javascript
const gameEngine = (() => {
.
.
  const checkWinner = (arr) => {
    const winCombo = playBoard.winningCombination;
    const result = winCombo.some((ele) => ele.every((array) => arr.includes(array)));
    return result;
  };
.
.
})();
```

Function that takes in user's grid selection as array and check a match in winningCombinations array. 

The <strong>some()</strong> method tests whether at least one element in the array passes the test implemented by the provided function. It returns a Boolean value.

The <strong>every()</strong> method tests whether all elements in the array pass the test implemented by the provided function. It returns a Boolean value.

The <strong>includes()</strong> method determines whether an array includes a certain value among its entries, returning true or false as appropriate.

In summary, regards of the elements order the function above matches for numbers in subarray of winnigCombination that is out of order and has other non matching numbers. 

References [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some), [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some), [here](The every() method tests whether all elements in the array pass the test implemented by the provided function. It returns a Boolean value.) and [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes).

<br>
<br>
```javascript
const gameEngine = (() => {
.
.
const checkPlay = (cells, cellNum) => {
    if (playBoard.gridBoard[cellNum] === '') {
      playBoard.gridBoard[cellNum] = currPlayer.mark;
      cells[cellNum].innerHTML += currPlayer.mark;
      currPlayer.playArr.push(Number(cellNum));

      if (checkWinner(currPlayer.playArr)) {
        const modal = document.getElementById('myModal');
        modal.style.display = 'block';
        endGame();

        const span = document.getElementsByClassName('close')[0];
        span.onclick = function setSpan() {
          modal.style.display = 'none';
          newRound();
          clearBoard();
        };
      } else {
        changePlayers();
        numPlays += 1;
        // detecting a draw
        if (numPlays > 8) {
          setStatus("It's a tie!");
        }
      }
.
.
})();
```

Takes in player grid selections as array indices seperately from front end. Calls checkWinner to check for "winningCombinations". If winner is found, modal appears announcing which player won. Calls "scoreBoard" and "newrRound()". Otherwise "changePlayers()", increment player's turn and check for draw.

<br>
<br>
```javascript
const gameEngine = (() => {
.
.
  const endGame = () => {
    numPlays = 0;
    setWinner(`${currPlayer.name} won!`);
  };
.
.
})();
``` 

"endGame()" resets player's turn and calls setWinner() to display who is the winner.

<br>
<br>
<br>
## 7. newRound()
```javascript
const gameEngine = (() => {
.
.
  const newRound = () => {
    if (player1 === currPlayer) {
      player1 = playerGenerator(player1.name, player1.mark, player1.wins += 1, []);
      player2 = playerGenerator(player2.name, player2.mark, player2.wins, []);
    } else {
      player1 = playerGenerator(player1.name, player1.mark, player1.wins, []);
      player2 = playerGenerator(player2.name, player2.mark, player2.wins += 1, []);
    }
    playBoard.gridBoard = ['', '', '', '', '', '', '', '', ''];
    changePlayers();
    scoreboard();
  };
.
.
})();
``` 

"newRound()" increments winners wins, reinitializes gridBoard, "changePlayers" and calls "scoreBoard".

<br>
<br>
<br>
## 8. eventListeners
```javascript
const gameEngine = (() => {
.
.
  const cells = document.querySelectorAll('.cell');
  cells.forEach((cell) => {
    cell.addEventListener('click', function setEvtListener() {
      checkPlay(cells, this.dataset.index);
    });
  });
.
.
})();
```

Accepts player's grid input as X or O.

<br>
<br>
```javascript
const gameEngine = (() => {
.
.
  document.querySelector('.game-restart').addEventListener('click', clearBoard);
  document.querySelector('.endGameButton').addEventListener('click', () => {
    window.location.reload();
  });
.
.
})();
```

Links to button for newRound or reload the game that will purge all previously stored data.

