`scan()` takes and combines them using a reduce function supplied by a user passing through the latest (running) value of an accumulator unlike [fold()](./Utility:-fold()), which passes it through only once when a stream ends.

It is returned by `require('object-stream/functional/utils/scan')` and it is based on [Transform]().

Check out its sister utility: [fold()](./Utility:-fold()) (AKA [reduce()](./Utility:-reduce())). API-wise it is a twin of `fold()`.