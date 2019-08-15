This function takes a list of JavaScript functions (regular and/or asynchronous function, regular and/or asynchronous generator functions) and returns an asynchronous generator function. When it is called with a value it passes it to the first function, which result goes to the next and so on. Final results are yielded asynchronously.

`fun()` shares the API and most of its behavior with [gen()](./gen()). The main difference is that `fun()` returns an asynchrnous function, which can return `none` for no values, values wrapped in `many()` for multiple values or a singular value directly. It can be used on Node &ge; 8.

Example:

```js
const fun = require('@object-stream/fun');

// using async and generators
const pipe = fun(
  async id => await getRecord(id),
  record => record.parentId,
  async function* (parentId) {
    const children = await getChildren(parentId);
    for (const child of children) {
      yield getRecord(child.id);
    }
  }
);

// possible use of the pipe
(async () => {
  for (const value of [1, 2, 3]) {
    const result = await pipe(value);
    if (isMany(result)) {
      for (const record of getManyValues(result)) {
        await writeToFile(record);
      }
    } else if (result !== none) {
      await writeToFile(result);
    }
  }
})();
```

More uniform use of a pipe:

```js
// using async and generators
const pipe = fun.asArray(
  async id => await getRecord(id),
  record => record.parentId,
  async function* (parentId) {
    const children = await getChildren(parentId);
    for (const child of children) {
      yield getRecord(child.id);
    }
  }
);

// possible use of the pipe
(async () => {
  for (const value of [1, 2, 3]) {
    for (const record of await pipe(value)) {
      await writeToFile(record);
    }
  }
})();
```

The very first element of a pipeline can be an object with a [built-in iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator). In this case the first call to the resulting function will start iterations ignoring the initial value:

```js
// trivial pipe for processing numbers
const pipe = fun([1, 2, 3], x => x * x, x => x + 1);

(async () => {
  console.log([...getManyValues(await pipe())]);
})();
// [2, 5, 10]
```

# `fun(...fns)`

The function takes arguments, which are usually functions, and chain them together creating a pipe.
It returns an asynchronous function described below.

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

The resulting function is an asynchronous function, which takes a value and yields zero or more values (see exceptions above):

* If it is called with a regular value, it runs it through the pipeline producing the result.
* If it is called with a special value [none](./defs#none) it means that the processing is finished and we are entering the flush cycle.
  * Every function, which is marked with [flushable()](./defs#flushablewrite-final--null), will be called with `none`. It can produce results passed down the pipeline.
  * After the flush cycle, no more data processing is allowed.

All resulting functions are automatically marked with [flushable()](./defs#flushablewrite-final--null) as "flushable".

The resulting function can return one of three values:

* `none` if no values were produced.
* an object, which wraps many (&ge; 2) values. In this case `isMany(value)` returns a truthy value and the underlying array can be retrieved with `getManyValues(value)`.
* otherwise, it is a singular value which was returned by a pipeline.

## Implementation notes

Internally this function accumulates multiple values using an array. It means that they all should fit in memory.

Alternatives:

* `fun.asArray()` &mdash; (described below) similar to `fun()`, but always returns an array. For example, it returns an empty array for no values. A uniform return type simplifies processing results.
* `fun.next()` &mdash; (described below) does not have a requirement to keep things in memory.
* [gen()](./gen()) &mdash; sidesteps almost all issues producing values as a generator. This option requires Node &ge; 10.

Internally `fun()` is based on `fun.asArray()`, which, in turn, is based on `fun.collect()`, which, in turn, is based on `fun.next()`.

# Static properties

## `fun.asArray(...fns)`

It is similar to `fun()`, but it always returns an array of produced values. For example, it returns an empty array for no values. Otherwise, it works the same and has the same requirements for its arguments.

### Implementation notes

Internally this function accumulates multiple values using an array. It means that they all should fit in memory.

Internally `fun.asArray()` is based on `fun.collect()`, which, in turn, is based on `fun.next()`.

`fun()` is based in `fun.asArray()`.

## `fun.collect(collect, fns)`

This function takes two arguments and returns an asynchronous function just like `fun()` and `fun.asArray()`.

The arguments:

* `collect(value)` &mdash; a function, which takes a produced value.
* `fns` &mdash; an array of functions. See the corresponding argument of `fun()` for more details.

The returned function satisfies all conditions mentioned in `fun()` and `fun.asArray()`.

### Implementation notes

Internally `fun.collect()` is based on `fun.next()`.

`fun.asArray()` is based in `fun.collect()`. `fun()` is based on `fun.asArray()`.

## `fun.next(value, fns, index, collect)`

This is the workhorse of the module. It takes the following arguments:

* `value` &mdash; any suitable value for a processing.
* `fns` &mdash; an array of functions to pass `value` through. It can be any functions including asynchronous ones, generators, or asynchronous generators.
* `index` &mdash; a non-negative integer value, which serves an index in `fns` to start the processing from. Usually, it is used for recursive calls, while users start processing from `0`.
* `collect(value)` &mdash; a function, which is called for every produced value. It can be used to accumulate results or pipe them directly to other facilities, like streams.

`next()` returns nothing.

### Implementation notes

`fun.collect()` is based on `fun.next()`. `fun.asArray()` is based in `fun.collect()`. `fun()` is based on `fun.asArray()`.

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
