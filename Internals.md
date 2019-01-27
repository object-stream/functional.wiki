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

## `final(value)`

This function produces a simple wrapper for a value, which indicates that no further processing is required. The rest of the pipeline is ignored and the value is returned as a result. Usually, it is used to process some special values to avoid unnecessary processing:

```js
const pipe = gen(
  async id => await getRecord(id),
  // skip looking up children, if the record was not found
  record => record === null ? final(null) : record.parentId,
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

const final = value => ({[finalSymbol]: 1, value});
```

## `many(values)`

This function produces a simple wrapper for an array `values`, which indicates that it returns multiple values.
Instead of using this function, it is suggested to use a generator function if you can. It was implemented to be used on older JavaScript platforms that do not support asynchronous generators, e.g., Node < 10.

```js
const pipe = gen(
  async id => await getRecord(id),
  // skip looking up children, if the record was not found
  record => record === null ? final(null) : record.parentId,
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

## `flush(write, flush = null)`

Some functions may have an internal state, which should be flushed when a pipe is finished. One way to implement it as a function, which takes a special value `none` to indicate the final call (normally a function will never be called with `none`). Example:

```js
const sum = init => value => {
  if (value === none) return init;
  init += value;
  return none;
};

const pipe = gen(flush(sum(0)));
```

The function above will consume all numbers not passing through anything and when a pipe has finished it will emit the sum of all numbers.

Alternatively, it is possible to specify two separate functions. The second one will be called without a value when a pipe has finished:

```js
let acc = 0;

const sum = value => {
  acc += value;
  return none;
};

const flushSum = () => acc;

const pipe = gen(flush(sum, flushSum));
```

# Implementor-facing definitions

## `Stop`
## `StreamLike`
## `isFinal(value)`
## `isMany(values)`
## `isFlush(fn)`
## `markAsFlush(fn)`
## `isReadOnly(fn)`
## `markAsReadOnly(fn)`