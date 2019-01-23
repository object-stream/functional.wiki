`defs.js` defines some common constants and functions used by end users and implementors.

# User-facing definitions

## `none`

This constant is returned if a function (usually a regular or an asynchronous function) decided not to return a value. A common case is to use it to implement filter-like functions:

```js
// filter out all odd values:
const even = n => n % 2 === 1 ? none : n;
```

Internally it is defined as a named symbol:

```js
const none = Symbol.for('object-stream.none');
```

## `stop`

## `final(value)`

## `many(values)`

## `flush(fn)`

# Implementor-facing definitions

## `StreamLike`
## `isFinal(value)`
## `isMany(values)`
## `isFlush(fn)`
## `markAsFlush(fn)`
## `isReadOnly(fn)`
## `markAsReadOnly(fn)`