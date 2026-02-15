# Description

The `MicroTask` class is a utility designed to encapsulate a function (`fn`) that can be executed later. It allows for the creation of tasks that can be queued for execution in the microtask queue, ensuring they run after the current operation completes but before the next rendering.

Usually `MicroTask` is used as a base class for other classes that need to schedule tasks for execution in the microtask queue.

## Key features

- **Encapsulation**: Wraps a function for deferred execution.
- **Microtask Scheduling**: Can be used to schedule tasks that need to run immediately after the current script but before any rendering.
- **Promise Support**: Supports creating and resolving promises for asynchronous task completion.

## Technical specifications

`MicroTask` is available as a named and default export.

```js
const task = new MicroTask(fn);
```

### Constructor parameters

- `fn`: The function to be executed later. It will be called with queue-specific arguments, and its return value will be ignored by `enqueue()`,
  but it can be used by `schedule()` to resolve the task's promise.

### Instance properties

- `fn`: The function to be executed later. It will be called with queue-specific arguments, and its return value will be ignored by `enqueue()`,
  but it can be used by `schedule()` to resolve the task's promise.
- `isCanceled`: A boolean indicating whether the task has been canceled.
- `promise`: A promise that can be resolved when the task is executed or `null`.
- `settled`: A boolean indicating whether the task has been settled (resolved or rejected).

### Instance methods

- `makePromise()`: Creates a promise that can be resolved when the task is executed. Returns the task instance.
- `resolve(value)`: Resolves the task's promise with the specified value. Returns the task instance.
- `cancel(error)`: Cancels the task, preventing it from being executed. Returns the task instance. It is a no-op if the task has already been executed, canceled, or has no promise. If an error is provided, it will be used as the cause of the cancellation.

# Usage instructions

To use the `MicroTask` class, import it into your project and create an instance with the desired function:

```js
import MicroTask from 'time-queues/MicroTask.js';

const logTask = new MicroTask(() => console.log('Task executed!'));

// Execute the task
logTask.fn(); // Will log 'Task executed!'
logTask.promise; // null
logTask.isCanceled; // false
```

# Troubleshooting

- **Function Not Executing**: Ensure that the function passed to `MicroTask` is defined and can be executed without errors.
- **Microtask Queue Issues**: If tasks are not executing as expected, ensure that the microtask queue is being processed correctly in your environment.
- **Promise Not Resolving**: Make sure `makePromise()` is called before trying to resolve the task.

# See Also

- [MicroTaskQueue](./MicroTaskQueue) - Queue that manages MicroTasks
- [CancelTaskError](./CancelTaskError) - Error used when canceling tasks
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

