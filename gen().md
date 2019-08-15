This function takes a list of JavaScript functions (regular and/or asynchronous function, regular and/or asynchronous generator functions) and returns an asynchronous generator function. When it is called with a value it passes it to the first function, which result goes to the next and so on. Final results are yielded asynchronously.

Example:

```js
const gen = require('@object-stream');

// using async and generators
const pipe = gen(
  async id => await getRecord(id),
  record => record.parentId,
  async function* (parentId) {
    const children = await getChildren(parentId);
    for (let child of children) {
      yield getRecord(child.id);
    }
  }
);

// possible use of the pipe
(async () => {
  for (let value of [1, 2, 3]) {
    for await (let record of pipe(value)) {
      await writeToFile(record);
    }
  }
})();
```

The very first element of a pipeline can be an object with a [built-in iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator). In this case the first call to the resulting function will start iterations ignoring the initial value:

```js
// trivial pipe for processing numbers
const pipe = gen([1, 2, 3], x => x * x, x => x + 1);

(async () => {
  console.log([...pipe()]);
})();
// [2, 5, 10]
```

# `gen(...fns)`

The function takes arguments, which are usually functions, and chain them together creating a pipe.
It returns an asynchronous generator function described below.

Arguments can be any of:

* Regular function (see [function statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function), [function expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function), and [function object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)).
* [Asynchronous function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).
  * It could be a regular function that returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).
* [Generator function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*).
  * It could be a regular function that returns [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) conforming to the [iterator protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterator_protocol).
* Asynchronous generator function (see [for await...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of) and [Async iterators and generators](https://jakearchibald.com/2017/async-iterators-and-generators/)).
  * It could be a regular function that returns an object conforming the asynchronous iterator protocol.
* It could be a specially marked function, which is usually produced by [flushable()](./flushable()).
* The very first argument can be an object that supports the [iterable protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol) (both synchronous and asynchronous versions).
  * In this case the resulting function:
    * Can be called only once.
    * Ignores its only argument.
    * When the iterations are finished it immediately runs the flush cycle.

All functions are connected in a pipeline, where a result from one function goes as an argument to the next function. Functions produce values by returning values, while generators yield values. If no arguments are supplied, the resulting function is an identity function, which always returns its argument.

If a function wants to:

* Produce no value: it should return [none](./defs#none) value.
  * Example: ignore a value.
  * Generators do not use this feature. They simply don't yield a value.
* Produce a final value skipping the rest of the pipeline: wrap a value using [finalValue()](./defs#finalvaluevalue).
  * Example: process a special value, like `null`.
* Produce many values at once: wrap an array of values using [many()](./defs#manyvalues).
  * Generators do not use this feature. They simply yield multiple values.
* Stop a pipeline: it should return [stop](./defs#stop) value.
  * Similar to `none` described above but stops all further processing.

A function can request to be called with a special value [none](./defs#none), when the data processing is finished.
This feature is used to do final calculations, free buffers, and so on. Typically it is used for functions with an internal state. Alternatively, it is possible to supply two functions: one for regular processing and the other one for a finalizing. Usually both of them are done with [flushable()](./defs#flushablewrite-final--null).

The resulting function is an asynchronous generator function, which takes a value and yields zero or more values (see exceptions above):

* If it is called with a regular value, it runs it through the pipeline producing the result.
* If it is called with a special value [none](./defs#none) it means that the processing is finished and we are entering the flush cycle.
  * Every function, which is marked with [flushable()](./defs#flushablewrite-final--null), will be called with `none`. It can produce results passed down the pipeline.
  * After the flush cycle, no more data processing is allowed.

All resulting functions are automatically marked with [flushable()](./defs#flushablewrite-final--null) as "flushable".

## Implementation notes

Internally this function is implemented using `gen.next()`.

# Static properties

## `gen.next(value, fns, index)`

This is the workhorse of the module. It takes the following arguments:

* `value` &mdash; any suitable value for a processing.
* `fns` &mdash; an array of functions to pass `value` through. It can be any functions including asynchronous ones, generators, or asynchronous generators.
* `index` &mdash; a non-negative integer value, which serves an index in `fns` to start the processing from. Usually, it is used for recursive calls, while users start processing from `0`.

`next()` returns an asynchronous generator function.

### Implementation notes

`gen()` is implemented using `gen.next()`.

## Additional properties

The following properties are imported from [defs](./defs) module:

* `none`,
* `final(value)`,
* `isFinal(value)`,
* `getFinalValue(value)`,
* `many(array)`.
* `isMany(value)`,
* `getManyValues(value)`
* `stop`
* `Stop`
* `flushable(fn, final)`
* `isFlushable(fn)`

Presently all these properties are documented in [defs](./defs).