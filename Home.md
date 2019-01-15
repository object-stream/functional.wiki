Object-mode streams without a stream overhead using modern JavaScript.

This project allows wrapping a list of (asynchronous) functions and generators into efficient data pipelines and provides useful building blocks for such pipelines. Read [the backgrounder](./Backgrounder) to be in the know.

Various functional data processors can be trivially implemented: filters, maps, fold/scan/reducers, and so on.

# Documentation

* Main workhorses:
  * [gen()](./gen) &mdash; wraps a list of functions as an asynchronous generator function.
  * [fun()](./fun) &mdash; wraps a list of functions as an asynchronous function.
* Utilities:
  * [take()](./take), [takeWithSkip()](./takeWithSkip), [takeWhile()](./takeWhile) &mdash; take items from a stream for processing.
  * [skip()](./skip), [skipWhile()](./skipWhile) &mdash; skip items from a stream.
  * [fold()](./fold), [scan()](./scan), [reduce()](./reduce) &mdash; combine stream values with an accumulator.

# Installation

```bash
npm i --save @object-stream/functional
# or: yarn add @object-stream/functional
```

