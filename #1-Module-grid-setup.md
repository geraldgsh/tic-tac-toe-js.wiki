## Module Setup

```javascript
const playBoard = (() => {
.
.
})();
```
Build module pattern above to host the following arrays.

```javascript
const playBoard = (() => {
  const gridBoard = ['', '', '', '', '', '', '', '', ''];
.
.
})();
```

Gridboard array to store player's selections

const playBoard = (() => {
.
const winningCombination = [
    [0, 1, 2],
    [3, 4, 5],
    [6, 7, 8],
    [0, 4, 8],
    [2, 4, 6],
    [0, 3, 6],
    [1, 4, 7],
    [2, 5, 8],
  ];
.
.
})();
```

Array of vertical, horizontal and diagonal grid combinations for reference.

```javascript
const playBoard = (() => {
.
.
return {
    gridBoard,
    winningCombination,
  };
})();
```

Return both arrays in module so it will be publicly accessible.

References [here](https://www.theodinproject.com/courses/javascript/lessons/factory-functions-and-the-module-pattern), [here](https://www.youtube.com/watch?v=pOfwp6VlnlM), [here](https://www.youtube.com/watch?v=3pXVHRT-amw) and [here](https://dev.to/tomekbuszewski/module-pattern-in-javascript-56jm).