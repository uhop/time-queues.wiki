# Description

`FrameQueue` is a specialized queue that extends [ListQueue](./ListQueue) and uses the browser's [requestAnimationFrame()](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame) API to schedule tasks for execution during the browser's animation frame. This makes it ideal for tasks related to animations, visual updates, or operations that need to be synchronized with the browser's rendering cycle.

Usually `FrameQueue` is used for animation-related tasks or operations that need to be executed just before the browser renders a new frame.

## Key features

- **Animation Frame Execution**: Tasks are executed during the browser's animation frame using `requestAnimationFrame()`.
- **Batch Processing**: Configurable batch size for controlling how many tasks are processed in a single animation frame.
- **Visual Synchronization**: Ensures tasks are executed at the optimal time for smooth animations and visual updates.

## Technical specifications

`FrameQueue` is available as a named and default export.

```js
const queue = new FrameQueue(paused, batchInMs);

// frameQueue is a global instance of FrameQueue:
// const frameQueue = new FrameQueue();
void frameQueue;
```

### Constructor parameters

- `paused`: A boolean indicating whether the queue should start in a paused state. Default is `false`.
- `batchInMs`: An optional number specifying the maximum time (in milliseconds) to spend executing tasks in a single animation frame. If undefined, all tasks are run in a single batch.

### Instance properties

- `paused`: A boolean indicating whether the queue is currently paused (inherited from `MicroTaskQueue`).
- `batch`: The batch size in milliseconds for running tasks. If undefined, all tasks are run in a single frame.
- `stopQueue`: A function or `null` that is used to stop the queue when paused. It's set by the `startQueue` method. This property is used internally by `pause()` and `resume()`.

### Instance getters

- `isEmpty`: A boolean indicating whether the queue is empty (inherited from `ListQueue`).

### Instance methods

- `pause()`: Pauses the queue, preventing tasks from being executed. If the queue is running, it calls the `stopQueue` function to halt execution. Returns the queue instance.
- `resume()`: Resumes the queue, allowing tasks to be executed again. If the queue is not empty, it calls the `startQueue` method to begin execution. Returns the queue instance.
- `enqueue(fn)`: Adds a new task to the queue. Returns the task instance.
- `dequeue(task)`: Removes a specified task from the queue. Returns the queue instance.
  - `task.cancel()` is called when the task is removed from the queue.
- `schedule(fn)`: Similar to `enqueue()`, but returns a task instance with a non-`null` `promise` property that resolves when the task is executed.
  - When the task is executed, the promise is resolved with the return value of `fn()`, or rejected with the error thrown by `fn()`, if any.
- `clear()`: Clears all tasks from the queue. Returns the queue instance.
  - `task.cancel()` is called for all tasks in the queue.
- `startQueue()`: Starts the queue by calling `requestAnimationFrame()` and returns a function that cancels the animation frame.

`fn` is a function that will be executed when the task is scheduled:

- It will be called with an object containing the following properties:
  - `timeStamp`: A `DOMHighResTimeStamp` provided by `requestAnimationFrame()`, indicating the time when the frame started processing.
  - `task`: The `MicroTask` instance representing the current task.
  - `queue`: The `FrameQueue` instance.
- It will be called in the context of the task object.
- Its return value will be ignored by `enqueue()`, but it can be used by `schedule()` to resolve the task's promise.

`task` is an instance of the `MicroTask` class. It is created by the `enqueue()` method when a new task is added to the queue.

## Additional exports

- `frameQueue`: A global instance of `FrameQueue`.

## Usage instructions

To use the `FrameQueue` class, import it into your project and create an instance:

```js
import {FrameQueue, frameQueue} from 'time-queues/FrameQueue.js';

// Use the default global queue (preferred)
frameQueue.enqueue(({timeStamp, task, queue}) => {
  console.log('Animation frame task with timestamp:', timeStamp);
});

// Or create your own queue with custom settings
const customQueue = new FrameQueue(false, 10);
customQueue.enqueue(({timeStamp, task, queue}) => {
  // Update animation based on timestamp
  updateAnimation(timeStamp);
});

// Control the queue
customQueue.pause(); // Pause the queue
customQueue.resume(); // Resume the queue
customQueue.clear(); // Clear all tasks
```

# Troubleshooting

- **Animation Not Smooth**: If animations are not smooth, consider adjusting the `batchInMs` parameter to ensure tasks don't take too long to execute in a single frame. Aim for tasks that complete within 16ms (for 60fps).
- **Tasks Not Executing**: Ensure that the browser supports `requestAnimationFrame()`. If not, consider using a polyfill.
- **Tasks Taking Too Long**: Break complex tasks into smaller chunks to avoid blocking the animation frame for too long.

# See Also

- [ListQueue](./ListQueue) - Parent class
- [IdleQueue](./IdleQueue) - Browser idle queue
- [Scheduler](./Scheduler) - Time-based scheduling
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

