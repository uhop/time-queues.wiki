# Description

_Since version 1.3.0._

The `batch` function runs asynchronous operations in parallel, with a configurable limit on how many operations run simultaneously. It accepts an array of functions, promises, or values and returns a promise that resolves when all operations have completed. This function is modeled after `Promise.all()` but with controlled parallelism.

## Key features

- Executes asynchronous operations with a configurable concurrency limit
- Handles mixed input types: functions (that return promises), promises, and values
- Maintains result order corresponding to input order
- Supports configurable parallelism limit (default is 4)
- Properly handles errors &mdash; rejects immediately if any operation fails

## Technical specifications

`batch` is available as a named and default export.

```js
import batch from 'time-queues/batch.js';
```

### Function signature

```ts
batch(fns: ((() => PromiseLike<unknown>) | PromiseLike<unknown> | unknown)[], limit?: number): Promise<unknown[]>
```

### Parameters

- `fns`: an array of parameterless functions (asynchronous or not), promises, or values
- `limit`: how many asynchronous operations to run in parallel (default is 4)

### Return value

A promise that resolves when all functions have completed to an array of results

# Usage instructions

```js
import batch from 'time-queues/batch.js';

// Example with functions returning promises
const promises = [() => fetch('/api/data1'), () => fetch('/api/data2'), () => fetch('/api/data3')];

batch(promises, 2).then(results => {
  console.log('All requests completed:', results);
});

// Example with mixed types
const mixed = [() => Promise.resolve(1), fetch('/api/data'), 'static value', 42];

batch(mixed).then(results => {
  console.log('Mixed results:', results); // [1, Response, 'static value', 42]
});
```

# Troubleshooting

- **All operations fail**: If the batch fails, check that all functions return valid promises or values. If a function throws an error, the entire batch will reject.
- **Unexpected results order**: The results array maintains the same order as the input array, regardless of completion order.
- **Limit not working**: Ensure the limit parameter is a positive integer. Values less than 1 will be set to 1.
- **Memory issues with large arrays**: For very large arrays of operations, consider batching them into smaller chunks to avoid memory pressure.

# See Also

- [LimitedQueue](./LimitedQueue) - Queue with concurrency control
- [Scheduler](./Scheduler) - Time-based task scheduling
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

