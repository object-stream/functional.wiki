`skip()` skips a given number of items from the beginning of stream.

It is returned by `require('object-stream/functional/utils/skip')`.

# `skip(n)`

It takes one argument and returns either [none](./defs#none) for skipped values or a value itself:

* `n` &mdash; an integer positive number of stream elements to skip from the beginning.

# Examples

```js
const comp = require('object-stream/functional');
const skip = require('object-stream/functional/utils/skip');

// skip 3 items
const pipeline = comp(
  skip(3),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 16, 25
```
