`takeWithSkip()` takes a given number of items from a stream optionally skipping some elements before that. It fits the popular offset/limit metaphor to slice streams. While it can be implemented as a combination of [skip()](./Utility:-skip()) and [take()](./Utility:-take()) it is provided here for the sake of better efficiency.

It is returned by `require('object-stream/functional/utils/takeWithSkip')`.

# `takeWithSkip(n [, skip [, finalValue]])`

The function takes from one to three arguments and returned a passed value, [none](./defs#none) for skipped values or `finalValue` for rejected values after the taken series.

* `n` &mdash; a positive integer, which indicates how many values to take. All other values are going to be rejected.
* `skip` &mdash; a non-negative integer, which indicates how many values to skip from the beginning of stream. All skipped values will produce no values (see [none](./defs#none)). The default: 0.
* `finalValue` &mdash; an arbitrary object, which indicates a rejected value. Two popular values are:
  * [none](./defs#none) to produce no values for rejected stream values. 
  * [stop](./defs#stop), which terminates a pipeline by throwing [Stop](./defs#stop-1) exception. This option is useful to terminate potentially infinite streams when we sampled all required values.

  The default: `stop`.

# Examples

```js
const comp = require('object-stream/functional');
const takeWithSkip = require('object-stream/functional/utils/takeWithSkip');

// skip 1 item, take next 2
const pipeline = comp(
  takeWithSkip(2, 1),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 4, 9

// less performant version:
const take = require('object-stream/functional/utils/take');
const skip = require('object-stream/functional/utils/skip');
// skip 1 item, take next 2
const pipeline = comp(
  skip(1),
  take(2),
  x => x * x
);
// input:  1, 2, 3, 4, 5
// output: 4, 9
```
