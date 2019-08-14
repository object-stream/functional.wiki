`fold()` takes and combines values using a reduce function supplied by a user. When a stream is ended, `fold()` passes through a single value: the last value of an accumulator. The functionality is similar to [Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce).

It is returned by `require('object-stream/functional/utils/fold')` and it is based on [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform).

[reduce()](./Utility:-reduce()) is its alias.

Check out its sister utilities: [scan()](./Utils:-scan()). API-wise it is a twin of `scan()`.

# Factory function: `fold(fn, initial)`

It takes two arguments and returns [none](./defs#none) while accumulating a value, and an accumulated result when a stream is finished:

* `fn` &mdash; a function (can be an asynchronous function), which takes two arguments:
  * `acc` &mdash; an accumulated value so far.
  * `value` &mdash; new value from a stream.

  Its return value should be a new accumulator object.

* `initial` &mdash; an initial value of the accumulator.

# Examples

```js
const comp = require('object-stream/functional');
const fold = require('object-stream/functional/utils/fold');

const pipeline = comp(
  x => x * x,
  fold((acc, value) => acc + value, 0)
]);
// input:  1, 2, 3, 4, 5
// output: 55
```
