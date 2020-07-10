# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]
[![Dependencies][deps-img]][deps-url]
[![devDependencies][dev-deps-img]][dev-deps-url]

[npm-img]:      https://img.shields.io/npm/v/@object-stream/functional.svg
[npm-url]:      https://npmjs.org/package/@object-stream/functional
[deps-img]:     https://img.shields.io/david/object-stream/functional.svg
[deps-url]:     https://david-dm.org/object-stream/functional
[dev-deps-img]: https://img.shields.io/david/dev/object-stream/functional.svg
[dev-deps-url]: https://david-dm.org/object-stream/functional?type=dev
[node-ci-img]:  https://github.com/object-stream/functional/workflows/Node.js%20CI/badge.svg?branch=master
[node-ci-url]:  https://github.com/object-stream/functional/actions?query=workflow%3A%22Node.js+CI%22
[snyk-img]:     https://snyk.io/test/github/object-stream/functional/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/object-stream/functional?targetFile=package.json

# About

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
