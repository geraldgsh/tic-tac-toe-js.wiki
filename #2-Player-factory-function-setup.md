## Factory function

```javascript
const playerGenerator = () => ({
.
.
});
```

Basic factory function setup above.

```javascript
const playerGenerator = (name, mark, wins, playArr) => ({
  name,
  mark,
  wins,
  playArr,
});
```

Code block above acts as repository to store player's name, symbol, winnings and player's grid selections. From the front end, factory receives name input and player grid selection. While mark is defaulted only to either "X" or "Y". Wins are automatically added when either player wins a round. Variables above are constantly updated with player's selections.