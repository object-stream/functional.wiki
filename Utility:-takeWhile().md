`takeWhile()` takes items as long as a function returns a truthy value, then all items are ignored.

It is returned by `require('object-stream/functional/utils/takeWhile')`.

# `takeWhile(fn [, finalValue])`

The function takes one or two arguments and returned a passed value or `finalValue`.

* `fn` &mdash; a function or an asynchronous function, which takes a value as an argument and returns a truthy or falsy value. As soon as the first falsy value is returned all stream values will be ignored unconditionally.
* `finalValue` &mdash; an arbitrary object, which indicates a rejected value. Two popular values are:
  * [none](./defs#none) to produce no values for rejected stream values. 
  * [stop](./defs#stop), which terminates a pipeline by throwing [Stop](./defs#stop-1) exception. This option is useful to terminate potentially infinite streams when we sampled all required values.

  The default: `none`.

# Examples

```js
const comp = require('object-stream/functional');
const takeWhile = require('object-stream/functional/utils/takeWhile');

// take small values at the beginning
const pipeline = comp(
  takeWhile(x => x < 3),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 1, 4
```
