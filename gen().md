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

# `gen.next(value, fns, index)`

# Additional properties