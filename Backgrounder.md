While `npm` has thousands of projects dealing with building pipelines out of functions, most of them are far from being practical for simple reasons:

1) Pipelines should handle asynchronous operations &mdash; an I/O of any kind, network access, database requests, writing to files, and so on.
2) Individual functions should be able to produce multiple values or none at all.

Obviously, pipelines made from trivially connected (output-to-input) functions don't cut it. That's why we have streams in spite of their overhead. But recently we got native JavaScript constructs, which can be used for that: [asynchronous generators and `for-await` loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).

Originally `fun()` was the first generation of functional wrappers, which covered all bases yet predates asynchronous generators. In order to avoid the pitfalls it uses special values:

* `none` &mdash; this value is returned when we want to indicate that no value was produced by a current function.
* `final(value)` &mdash; this function returns a specially wrapped value, which is used as a final value for a pipeline. Effectively it skips the rest of functions.
* `many(values)` &mdash; this function returns a specially wrapped array of values (0 or more) so multiple values can be returned.

Obviously, a function can return "normal" values, which will be passed through except for:

* `then`-able like `Promise` will be resolved before proceeding. Examples:
  ```js
  const f = value => new Promise(resolve => setTimeout(() => resolve(value), 50));
  const g = async id => await getObjectFromDB(id);
  ```
* `next`-able supporting [the iterable protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol). Examples:
  ```js
  const f = function* (x) { yield x; yield x + 1; };
  const g = async function* (id) { yield* getChildrenFromDB(id); };
  ```