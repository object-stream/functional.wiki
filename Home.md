Object-mode streams without a stream overhead using modern JavaScript.

This project allows wrapping a list of (asynchronous) functions and generators into efficient data pipelines and provides useful building blocks for such pipelines. Read [the backgrounder](./Backgrounder) to be in the know.

Various functional data processors can be trivially implemented: filters, maps, fold/scan/reducers, and so on.

# Documentation

* Main workhorses:
  * [gen()](./gen()) &mdash; wraps a list of functions as an asynchronous generator function.
  * [fun()](./fun()) &mdash; wraps a list of functions as an asynchronous function.
* Utilities:
  * [take()](./Utility:-take()), [takeWithSkip()](./Utility:-takeWithSkip()), [takeWhile()](./Utility:-takeWhile()) &mdash; take items from a stream for processing.
  * [skip()](./Utility:-skip()), [skipWhile()](./Utility:-skipWhile()) &mdash; skip items from a stream.
  * [fold()](./Utility:-fold()), [scan()](./Utility:-scan()), [reduce()](./Utility:-reduce()) &mdash; combine stream values with an accumulator.
* Implementing your own pipelines (see [defs](./defs) for more details):
  * [none](./defs#none) &mdash; produce no value.
    * usually not used in generator functions.
  * [stop](./defs#stop) &mdash; produce no value and stop a pipeline.
    * used in `take`-like filters.
    * Companions: [Stop](./defs#stop-1).
  * [many()](./defs#manyvalues) &mdash; produce multiple values at once.
    * usually not used in generator functions.
    * Companions: [isMany()](./defs#ismanyvalue), [getManyValues()](./defs#getmanyvaluesvalue).
  * [finalValue()](./defs#finalvaluevalue) &mdash; produce a final value and skip the rest.
    * used to implement [Maybe](https://en.wikipedia.org/wiki/Monad_(functional_programming)#An_example:_Maybe)-like processing.
    * Companions: [isFinalValue()](./defs#isfinalvaluevalue), [getFinalValue()](./defs#getfinalvaluevalue).
  * [flushable()](./defs#flushablewrite-final--null) &mdash; used to implement functions with an internal state, which should be "flushed" when a stream has ended.
    * Companions: [isFlushable()](./defs#isflushablefn).

# Installation

```bash
npm i --save @object-stream/functional
# or: yarn add @object-stream/functional
```
