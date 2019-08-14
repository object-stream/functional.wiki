`reduce()` is an alias of [fold()](./Utility:-fold()).

# Examples

```js
const comp = require('object-stream/functional');
const reduce = require('object-stream/functional/utils/reduce');

const pipeline = comp(
  x => x * x,
  reduce((acc, value) => acc + value, 0)
]);
// input:  1, 2, 3, 4, 5
// output: 55
```
