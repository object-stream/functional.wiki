`take()` takes a given number of items from a stream.

It is returned by `require('object-stream/functional/utils/take')`.

# `take(n [, finalValue])`

The function takes one or two arguments and returned a passed value or `finalValue`.

* `n` &mdash; a positive integer, which indicates how many values from the beginning on stream to take. All other values are going to be rejected.
* `finalValue` &mdash; an arbitrary object, which indicates a rejected value. Two popular values are:
  * [none](./defs#none) to produce no values for rejected stream values. 
  * [stop](./defs#stop), which terminates a pipeline by throwing [Stop](./defs#stop-1) exception. This option is useful to terminate potentially infinite streams when we sampled all required values.

  The default: `stop`.

# Examples

```js
const comp = require('object-stream/functional');
const take = require('object-stream/functional/utils/take');

// take 3 items
const pipeline = comp(
  take(3),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 1, 4, 9
```
