`skipWhile()` skips items as long as a function returns a truthy value, then all items are passed.

It is returned by `require('object-stream/functional/utils/skipWhile')`.

# `skipWhile(fn)`

It takes one argument and returns either [none](./defs#none) for skipped values or a value itself:

* `fn` &mdash; a function or an asynchronous function, which takes a value as an argument and returns a truthy or falsy value. As soon as the first falsy value is returned all stream values will be passed unconditionally.

# Examples

```js
const comp = require('object-stream/functional');
const skipWhile = require('object-stream/functional/utils/skipWhile');

// skip small values at the beginning
const pipeline = comp(
  skipWhile(x => x < 3),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 9, 16, 25
```
