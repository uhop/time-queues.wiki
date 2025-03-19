# Description

The `MicroTask` class is a utility designed to encapsulate a function (`fn`) that can be executed later. It allows for the creation of tasks that can be queued for execution in the microtask queue, ensuring they run after the current operation completes but before the next rendering.

Usually `MicroTask` is used as a base class for other classes that need to schedule tasks for execution in the microtask queue.

## Key features

- **Encapsulation**: Wraps a function for deferred execution.
- **Microtask Scheduling**: Can be used to schedule tasks that need to run immediately after the current script but before any rendering.

## Technical specifications

```js
const task = new MicroTask(fn);
```

- **Parameters**:
  - `fn`: The function to be executed later. It will be called with queue-specific arguments, and its return value will be ignored.
- **Return Value**: Returns an instance of the `MicroTask` class.

# Usage instructions

To use the `MicroTask` class, import it into your project and create an instance with the desired function:

```js
import MicroTask from 'time-queues/MicroTask.js';

const logTask = new MicroTask(() => console.log('Task executed!'));

// Execute the task
logTask.fn(); // Will log 'Task executed!'
```

# Troubleshooting

- **Function Not Executing**: Ensure that the function passed to `MicroTask` is defined and can be executed without errors.
- **Microtask Queue Issues**: If tasks are not executing as expected, ensure that the microtask queue is being processed correctly in your environment.
