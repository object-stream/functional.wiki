`defs.js` defines some common constants and functions used by end users and implementors.

# User-facing definitions

Constants and functions in this section are used by end users to implement their own pipe functions.

## `none`

This constant is returned if a function (usually a regular or an asynchronous function) decided not to return a value. A common case is to use it to implement filter-like functions:

```js
// filter out all odd values:
const even = n => n % 2 === 1 ? none : n;

const pipe = gen(even);
```

Internally it is defined as a named symbol:

```js
const none = Symbol.for('object-stream.none');
```

## `stop`

Just like `none` it indicates that no value was produced, but additionally, it requests to stop iterating if possible. A common case is to use it to implement intelligent "takers":

```js
// take n elements and stop
const take = n => value => n-- > 0 ? value : stop;

const pipe = gen(take(5));
```

The taker above can be used with potentially infinite streams.

Internally it is defined as a named symbol:

```js
const stop = Symbol.for('object-stream.stop');
```

Usually when pipeline implementations encounter this symbol they throw `Stop` exception defined below. Your code can watch for it to bail out of iterations earlier.

## `finalValue(value)`

This function produces a simple wrapper for a value, which indicates that no further processing is required. The rest of the pipeline is ignored and the value is returned as a result. Usually, it is used to process some special values to avoid unnecessary processing:

```js
const pipe = gen(
  async id => await getRecord(id),
  // skip looking up children, if the record was not found
  record => record === null ? finalValue(null) : record.parentId,
  async function* (parentId) {
    const children = await getChildren(parentId);
    for (let child of children) {
      yield getRecord(child.id);
    }
  },
  async record => await writeToFile(record)
);
```

Internally it is implemented using a named symbol:

```js
const finalSymbol = Symbol.for('object-stream.final');

const finalValue = value => ({[finalSymbol]: 1, value});
```

## `many(values)`

This function produces a simple wrapper for an array `values`, which indicates that it returns multiple values.
Instead of using this function, it is suggested to use a generator function if you can. It was implemented to be used on older JavaScript platforms that do not support asynchronous generators, e.g., Node < 10.

```js
const pipe = gen(
  async id => await getRecord(id),
  // skip looking up children, if the record was not found
  record => record === null ? finalValue(null) : record.parentId,
  async parentId => {
    const children = await getChildren(parentId);
    const records = [];
    for (let child of children) {
      const record = await getRecord(child.id);
      records.push(record);
    }
    return many(records);
  },
  async record => await writeToFile(record)
);
```

Internally it is implemented using a named symbol:

```js
const manySymbol = Symbol.for('object-stream.many');

const many = values => ({[manySymbol]: 1, values});
```

## `flushable(write, final = null)`

Some functions may have an internal state, which should be flushed when a pipe is finished. One way to implement it as a function, which takes a special value `none` to indicate the final call (normally a function will never be called with `none`). Example:

```js
const sum = init => value => {
  if (value === none) return init;
  init += value;
  return none;
};

const pipe = gen(flushable(sum(0)));
```

The function above will consume all numbers not passing through anything and when a pipe has finished it will emit the sum of all numbers.

Alternatively, it is possible to specify two separate functions. The second one will be called without a value when a pipe has finished:

```js
let acc = 0;

const sum = value => {
  acc += value;
  return none;
};

const finalSum = () => acc;

const pipe = gen(flushable(sum, finalSum));
```

Internally it is implemented using a named symbol:

```js
const flushSymbol = Symbol.for('object-stream.flush');

const flushable = (write, final = null) => {
  const fn = final ? value => (value === none ? final() : write(value)) : write;
  fn[flushSymbol] = 1;
  return fn;
};
```

# Implementor-facing definitions

## `Stop`

`Stop` is an exception constructor based on `Error`. It can be thrown when a pipeline encounters `stop` (described above), which can be used in implementing `take()`-like filters. User's code can take advantage of it to bail out of iterations early.

Internal implementation:

```js
class Stop extends Error {}
```

## `isFinalValue(value)`

This function returns a truthy value if its argument is a final value wrapped by `finalValue()` or a falsy value otherwise.

Internal implementation:

```js
const isFinalValue = o => o && o[finalSymbol] === 1;
```

## `getFinalValue(value)`

This function returns a value, which was wrapped by `finalValue()`.

Before calling this function make sure that its argument was created by `finalValue()`. One way to do it is to check with `isFinalValue()`.

Internal implementation:

```js
const getFinalValue = value => value.value;
```

## `isMany(values)`

This function returns a truthy value if its argument is a list of values wrapped by `many()` or a falsy value otherwise.

Internal implementation:

```js
const isMany = o => o && o[manySymbol] === 1;
```

## `getManyValues(value)`

This function returns an array, which was wrapped by `many()`.

Before calling this function make sure that its argument was created by `many()`. One way to do it is to check with `isMany()`.

Internal implementation:

```js
const getManyValues = value => value.values;
```

## `isFlushable(fn)`

This function returns a truthy value if its argument is a function wrapped by `flushable()` or a falsy value otherwise. When it is truthy it means that the function accepts `none` as a value to indicate that a pipe is finished processing values.

Internal implementation:

```js
const isFlushable = fn => fn && fn[flushSymbol] === 1;
```
