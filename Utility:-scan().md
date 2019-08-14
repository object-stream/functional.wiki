`scan()` takes and combines them using a reduce function supplied by a user passing through the latest (running) value of an accumulator unlike [fold()](./Utility:-fold()), which passes it through only once when a stream ends.

It is returned by `require('object-stream/functional/utils/scan')`.

Check out its sister utility: [fold()](./Utility:-fold()) (AKA [reduce()](./Utility:-reduce())). API-wise it is a twin of `fold()`.

# `scan(fn, initial)`

It takes two arguments and for every incoming value it returns a current value of the accumulator, while accumulating a new value:

* `fn` &mdash; a function (can be an asynchronous function), which takes two arguments:
  * `acc` &mdash; an accumulated value so far.
  * `value` &mdash; new value from a stream.

  Its return value should be a new accumulator object.

* `initial` &mdash; an initial value of the accumulator.

# Examples

```js
const comp = require('object-stream/functional');
const scan = require('object-stream/functional/utils/scan');

const pipeline = comp(
  x => x * x,
  scan((acc, value) => acc + value, 0)
]);
// input:  1, 2, 3, 4, 5
// output: 1, 5, 14, 30, 55
```
