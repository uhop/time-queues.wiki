# Description

The `defer` function is a utility that allows you to execute a given function after the current call stack has cleared. This is particularly useful for deferring execution until the browser is idle or for scheduling a function to run at a later time without blocking the main thread.

## Key features

- **Idle Scheduling**: Utilizes `requestIdleCallback` if available, falling back to `setTimeout` or `setImmediate` to ensure compatibility across environments.
- **Non-blocking**: Ensures that the function execution does not interfere with the main thread, allowing for smoother user experiences.

## Technical specifications

`defer` is available as a named and default export.

```js
defer(fn);
```

- **Parameters**:
  - `fn`: The function to be executed after the current call stack. It will be called with no arguments and its return value will be ignored.
- **Return Value**: Returns `undefined` as the function is executed asynchronously.

# Usage instructions

To use the `defer` function, import it into your project and pass the function you want to defer:

```js
import defer from 'time-queues/defer.js';

const log = () => console.log('Function executed!');

defer(log); // Will execute log after the current call stack is cleared
```

# Troubleshooting

- **Function Not Executing**: Ensure that the function passed to `defer` is defined and can be executed without errors.
- **Compatibility Issues**: If `requestIdleCallback` is not supported, ensure that the fallback methods are functioning as expected.

# See Also

- [sleep()](./sleep()) - Promise-based delay
- [IdleQueue](./IdleQueue) - Browser idle queue (uses defer internally)
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

