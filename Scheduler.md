# Description

`Scheduler` is a specialized queue that extends [MicroTaskQueue](./MicroTaskQueue) and provides functionality for scheduling tasks to be executed at a specific time or after a delay. It uses a min-heap data structure to efficiently manage and execute tasks in chronological order.

Usually `Scheduler` is used for time-based operations such as delayed execution, timeouts, intervals, and scheduling tasks to run at specific times.

## Key features

- **Time-Based Execution**: Schedule tasks to run after a specific delay or at a specific time.
- **Efficient Task Management**: Uses a min-heap data structure to efficiently manage tasks by execution time.
- **Pause and Resume**: Control the execution of scheduled tasks.
- **Promise-Based API**: Provides a promise-based interface for scheduling tasks.
- **Repeatable Tasks**: Support for creating tasks that repeat at regular intervals.

## Technical specifications

```js
const scheduler = new Scheduler(paused, tolerance);

// scheduler is a global instance of Scheduler:
// const scheduler = new Scheduler();
void scheduler;

// Create a repeating task:
const repeatingFn = repeat(fn, delay);

// Task is derived from MicroTask and used by Scheduler
void Task;
```

- **Parameters**:
  - `paused`: A boolean indicating whether the scheduler should start in a paused state.
  - `tolerance`: An optional number specifying the tolerance in milliseconds for comparing task execution times. Default is 4ms.
- **Return Value**: Returns an instance of the `Scheduler` class.

### Instance properties

- `paused`: A boolean indicating whether the queue is currently paused (inherited from `MicroTaskQueue`).
- `tolerance`: The tolerance in milliseconds for comparing task execution times.
- `stopQueue`: A function or `null` that is used to stop the queue when paused.

### Instance getters

- `isEmpty`: A boolean indicating whether the scheduler has any pending tasks.
- `nextTime`: The timestamp of the next scheduled task, or `Infinity` if the scheduler is empty.

### Instance methods

- `pause()`: Pauses the scheduler, preventing tasks from being executed. Returns the scheduler instance.
- `resume()`: Resumes the scheduler, allowing tasks to be executed. Returns the scheduler instance.
- `enqueue(fn, delay)`: Adds a new task to be executed after the specified delay or at the specified time. Returns the task instance.
- `dequeue(task)`: Removes a task from the scheduler. Returns the scheduler instance.
- `schedule(delay)`: Creates a promise that resolves after the specified delay. Returns a promise that resolves to an object containing the task and scheduler.
- `clear()`: Clears all tasks from the scheduler. Returns the scheduler instance.
- `startQueue()`: Internal method that starts the timer for the next task.

`fn` is a function that will be executed when the task is scheduled:

- It will be called with the following arguments:
  - `task`: The `Task` instance representing the current task.
  - `scheduler`: The `Scheduler` instance.
- Its return value will be ignored.

`delay` can be either:

- A number representing milliseconds to wait before executing the task.
- A `Date` object representing the absolute time when the task should be executed.

`task` is an instance of `Task`, which can be created by the `Scheduler`'s `enqueue()` method. It can be used to cancel the task.

## Additional exports

- `Task`: A class that extends `MicroTask` and adds time-related properties.
- `scheduler`: A global instance of `Scheduler`.
- `repeat(fn, delay)`: A function that creates a repeatable task by scheduling `fn` to run every `delay` milliseconds. Returns a function that can be passed to `enqueue()`.

## Usage instructions

To use the `Scheduler` class, import it into your project and create an instance:

```js
import {Scheduler, scheduler, repeat} from 'time-queues/Scheduler.js';

// Use the default global scheduler (preferred)
scheduler.enqueue((task, scheduler) => {
  console.log('This task runs after 1 second');
}, 1000);

// Schedule a task to run at a specific time
const futureDate = new Date();
futureDate.setMinutes(futureDate.getMinutes() + 5);
scheduler.enqueue((task, scheduler) => {
  console.log('This task runs 5 minutes from now');
}, futureDate);

// Use the promise-based API
async function delayedOperation() {
  console.log('Starting delayed operation');
  const {task, scheduler} = await scheduler.schedule(2000);
  console.log('Delayed operation completed after 2 seconds');
}

// Create a repeating task (runs every 3 seconds after 5 seconds delay)
scheduler.enqueue(
  repeat((task, scheduler) => {
    console.log('This task repeats every 3 seconds');
  }, 3000),
  5000
);

// Create your own scheduler with custom settings
const customScheduler = new Scheduler(false, 10);
customScheduler.enqueue((task, scheduler) => {
  console.log('Custom scheduler task');
}, 500);

// Control the scheduler
customScheduler.pause(); // Pause the scheduler
customScheduler.resume(); // Resume the scheduler
customScheduler.clear(); // Clear all tasks
```

# Troubleshooting

- **Tasks Not Executing**: Ensure that the scheduler is not paused. If it is, call `resume()` to start executing tasks.
- **Tasks Executing Too Early or Too Late**: Adjust the `tolerance` parameter when creating the scheduler to fine-tune the timing precision.
- **High CPU Usage**: If you have many repeating tasks, consider using longer intervals or consolidating multiple operations into fewer tasks.
- **Memory Leaks**: Ensure that you're properly removing tasks that are no longer needed, especially for repeating tasks that might run indefinitely.
