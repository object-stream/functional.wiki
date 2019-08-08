# Why?

While `npm` has thousands of projects dealing with building pipelines out of functions, most of them are far from being practical for simple reasons:

1) We need pipelines not for adding two numbers, but to handle massive data processing going over data dumps, collecting input from IoT devices, processing databases en masse. It means that pipelines **should handle asynchronous operations** &mdash; an I/O of any kind, network access, database requests, writing to files, and so on.
2) Individual functions **should be able to produce multiple values** or even none at all.
3) **Efficiency (both space and time) is paramount** when dealing with huge quantities of data. Even microseconds can add up to hours or more over billions of items.

Obviously, pipelines made from trivially connected (output-to-input) functions don't cut it. That's why we have [streams](https://nodejs.org/api/stream.html) in spite of their overhead. But recently we got native JavaScript constructs, which can be used for that: [asynchronous generators and `for-await` loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).

An asynchronous generator covers all the bases:

1) It can be asynchronous.
2) It can produce 0 or more values per input.
3) It is implemented by the language machinery rather than by some library code.

The problems with it:

* It is relatively recent. For example, it is supported only in Node >= 10 (simple asynchronous functions are supported since Node 8). At the time of this writing, the oldest supported Node LTS is 6.
  * Yet a time is on our side!
* Asynchronous functions are less efficient than regular functions. Generators are less efficient than asynchronous functions. Asynchronous generators are less efficient of them all. It would be nice to combine different types of functions.
  * Overtime implementations tend to be optimized.
  * Using new features we use a nice syntax sugar provided by the language.

# Answer: `fun()`

Originally [fun()](./fun()) was the first generation of functional wrappers, which covered all bases yet predates asynchronous generators and can be used in Node >= 8 (AWS, I am looking at you!). In order to avoid the pitfalls it uses special values:

* `none` &mdash; this value is returned when we want to indicate that no value was produced by a current function.
* `finalValue(value)` &mdash; this function returns a specially wrapped value, which is used as a final value for a pipeline. Effectively it skips the rest of the functions.
* `many(values)` &mdash; this function returns a specially wrapped array of values (0 or more) so multiple values can be returned.

Obviously, a function can return "normal" values, which will be passed through except for:

* `then`-able like [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) will be resolved before proceeding. Examples:
  ```js
  const f = value => new Promise(resolve =>
                       setTimeout(() => resolve(value), 50));
  const g = async id => await getObjectFromDB(id);
  ```
* `next`-able supporting [the iterable protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol). Examples:
  ```js
  const f = function* (x) { yield x; yield x + 1; };
  const g = async function* (id) { yield* getChildrenFromDB(id); };
  ```

All other values are passed as is.

`fun()` produces an asynchronous function. For practical reasons it comes in three versions:

1) `fun(...fns)` &mdash; it can return `none` and `many(values)`, which requires an interpretation.
   * Pro: it can be used recursively as a component inside of other `fun()` or `gen()`.
   * Con: an extra code to interpret the result.
   * Con: all results are kept in memory.
2) `fun.asArray(...fns)` &mdash; it always returns an array of values. For example, if a function produced no values, it'll be an empty array.
   * Pro: a unified way to represent a variable number of results.
   * Con: all results are kept in memory.
   * Con: it cannot be used recursively directly.
3) `fun.collect(collect, fns)` &mdash; it calls a callback function `collect` for every generated result.
   * Pro: no need to keep all results in memory.
   * Con: values wrapped in `many(values)` are still in memory.
   * Con: it cannot be used recursively directly.

If for some reasons those cons are critical to you there is another option. Read on.

# Answer: `gen()`

[gen()](./gen()) is the second generation of wrappers. It supports everything supported by `fun()`.

Why use it at all? As you can see above a function can produce multiple values (indicated by `many(values)`), but all of them should be in an array &rArr; should fit into memory. What if we want to produce trillions of huge data items? `gen()` doesn't have to keep more than one item in memory so potentially it has no memory size limitations.

A result of `gen()` can be used recursively inside of other `gen()` or `fun()` without any special processing.

# Answer: streams

While streams are relatively heavy-weight they can be very flexible. For example, they can fly several asynchronous operations simultaneously, throttle individual pipes using fancy back-pressure algorithms and even use multiprocessing for splitting the load.

`@object-stream/chain` uses streams to build efficient data pipelines and wraps functions produced by `fun()` and `gen()` with streams automatically. Check it out!
