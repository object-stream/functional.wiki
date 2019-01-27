This function takes a list of JavaScript functions (regular and/or asynchronous function, regular and/or asynchronous generator functions) and returns an asynchronous generator function. When it is called with a value it passes it to the first function, which result goes to the next and so on. Final results are yielded asynchronously.

Example:

```js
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
It returns an asynchronous generator function.

Arguments can be any of:

* Regular function (see [function statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function), [function expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function), and [function object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)).
* [Asynchronous function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).
  * It could be a regular function that returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).
* [Generator function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*).
  * It could be a regular function that returns [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) conforming the [iterator protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterator_protocol).
* an asynchronous generator function (see [for await...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of) and [Async iterators and generators](https://jakearchibald.com/2017/async-iterators-and-generators/)).
  * It could be a regular function that returns an object conforming the asynchronous iterator protocol.
* the very first argument can be an object that supports the [iterable protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol).

# `gen.next(value, fns, index)`

# Additional properties