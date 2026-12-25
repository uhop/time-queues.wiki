# Description

`PageWatcher` is a specialized queue that extends [ListQueue](./ListQueue) and monitors the page's lifecycle states. It allows you to execute tasks when the page transitions between different states (active, passive, hidden, frozen, terminated), making it ideal for managing resources based on the visibility and focus state of the page.

Usually `PageWatcher` is used to respond to page visibility changes and optimize resource usage based on the current state of the page.

## Key features

- **Page Lifecycle Monitoring**: Tracks page state transitions between active, passive, hidden, frozen, and terminated states.
- **Event-Based Execution**: Executes tasks when the page state changes.
- **Resource Management**: Helps optimize resource usage by responding to page visibility and focus changes.

## Technical specifications

`PageWatcher` is available as a named export. The default export is `pageWatcher`, a global instance of `PageWatcher`.

```js
const watcher = new PageWatcher(started);

// pageWatcher is a global instance of PageWatcher:
// const pageWatcher = new PageWatcher();
void pageWatcher;

// Helper function to automatically pause/resume queues based on page state:
const stateHandler = watchStates(queue, resumeStatesList);
```

### Constructor parameters

- `started`: A boolean indicating whether the watcher should start in an unpaused state. Default is `false`.

### Instance properties

- `paused`: A boolean indicating whether the queue is currently paused (inherited from `MicroTaskQueue`).
- `currentState`: A string representing the current state of the page. Possible values are 'active', 'passive', 'hidden', 'frozen', or 'terminated'.
- `stopQueue`: A function or `null` that is used to stop the queue when paused. This property is used internally by `pause()` and `resume()` (inherited from `ListQueue`).

### Instance getters

- `isEmpty`: A boolean indicating whether the queue is empty (inherited from `ListQueue`).

### Instance methods

- `pause()`: Pauses the queue and removes event listeners for page lifecycle events. Returns the queue instance.
- `resume()`: Resumes the queue and adds event listeners for page lifecycle events. Returns the queue instance.
- `enqueue(fn, initialize)`: Adds a new task to the queue. Returns the task instance.
  - If `initialize` is true, the function will be executed immediately with the current state. Default is `false`.
- `dequeue(task)`: Removes a specified task from the queue. Returns the queue instance.
  - `task.cancel()` is called when the task is removed from the queue.
- `schedule()`: Always throws an error. Added to prevent accidental usage.
- `clear()`: Clears all tasks from the queue. Returns the queue instance.
  - `task.cancel()` is called for all tasks in the queue.

`fn` is a function that will be executed when the page state changes:

- It will be called with the following arguments:
  - `state`: The new state of the page ('active', 'passive', 'hidden', 'frozen', or 'terminated').
  - `previousState`: The previous state of the page.
  - `task`: The `MicroTask` instance representing the current task.
  - `queue`: The `PageWatcher` instance.
- Its return value will be ignored.

`task` is an instance of the `MicroTask` class. It is created by the `enqueue()` method when a new task is added to the queue.

A page state can be one of the following strings:

- `active` &mdash; the page is a current window, it is visible and the user can interact with it.
- `passive` &mdash; the page is not a current window, it is visible, but the user cannot interact with it.
- `hidden` &mdash; the page is not visible.
- `frozen` &mdash; the page is suspended, no timers nor fetch callbacks can be executed.
- `terminated` &mdash; the page is terminated, no new tasks can be started.

## Additional exports

- `pageWatcher`: A global instance of `PageWatcher`.
- `watchStates(queue, resumeStatesList)`: A helper function that returns a callback for `PageWatcher` that automatically pauses or resumes a queue based on the page state.
  - `queue`: The queue to pause or resume.
  - `resumeStatesList`: An array of page states that should resume the queue. Default is `['active']`.

## Usage instructions

To use the `PageWatcher` class, import it into your project and create an instance:

```js
import {FrameQueue} from 'time-queues/FrameQueue.js';
import {PageWatcher, pageWatcher, watchStates} from 'time-queues/PageWatcher.js';

// Use the default global watcher (preferred)
pageWatcher.enqueue((state, previousState, task, queue) => {
  console.log(`Page state changed from ${previousState} to ${state}`);

  if (state === 'hidden') {
    // Page is hidden, pause expensive operations
    pauseExpensiveOperations();
  } else if (state === 'active') {
    // Page is active and focused, resume operations
    resumeExpensiveOperations();
  }
}, true); // Initialize immediately with current state

// The global watcher starts paused
pageWatcher.resume();

// Or create your own watcher
const customWatcher = new PageWatcher(true); // Start unpaused

// Use watchStates to automatically pause/resume a queue based on page state
const frameQueue = new FrameQueue();
pageWatcher.enqueue(watchStates(frameQueue, ['active']), true);
```

## Web workers

No page lifecycle event reaches a worker, so `currentState` stays `active` there, whatever the state of the page. The following table shows what happens to a worker when its page isn't active:

| Page state                | Dedicated worker        | Shared worker                                      |
| ------------------------- | ----------------------- | -------------------------------------------------- |
| Hidden                    | Runs at full speed      | Runs at full speed                                 |
| Frozen by the browser     | Suspended with the page | Runs                                               |
| In the back/forward cache | Suspended with the page | Runs while another page that uses it is still open |

These results were measured in Chrome 161, Firefox 162, and WebKitGTK 2.52. Of the three, only Chrome freezes a page outside the back/forward cache.

A suspended worker continues where it stopped, so it needs no code of yours. A hidden page is different: the browser slows down the timers of the page, but not the timers of its workers. That suits work that must go on in the background. To pause a worker's queue while the page is out of sight, send it the state from the page:

```js
import {pageWatcher} from 'time-queues/PageWatcher.js';

const worker = new Worker(new URL('./worker.js', import.meta.url), {type: 'module'});

pageWatcher.enqueue(state => worker.postMessage({pageState: state}), true);
pageWatcher.resume();
```

In `worker.js`, pass the state to the function that `watchStates()` returns:

```js
import {watchStates} from 'time-queues/PageWatcher.js';
import scheduler, {repeat} from 'time-queues/Scheduler.js';

const applyState = watchStates(scheduler, ['active', 'passive']);

addEventListener('message', event => {
  if ('pageState' in event.data) applyState(event.data.pageState);
});

scheduler.enqueue(
  repeat(() => console.log('tick'), 1000),
  1000
);
```

With `passive` in the list, the queue keeps running when the page loses focus but stays visible.

In TypeScript, the typings of time-queues 1.5.0 and earlier reject a `Scheduler` here, though the code runs. With those versions, cast it:

```ts
import type {ListQueue} from 'time-queues/ListQueue.js';

const applyState = watchStates(scheduler as unknown as ListQueue, ['active', 'passive']);
```

# Troubleshooting

- **Events Not Firing**: Ensure that the watcher is not paused. If it is, call `resume()` to start listening for page lifecycle events.
- **Unexpected Behavior in Different Browsers**: Be aware that page lifecycle events may behave differently across browsers. Test your implementation in multiple browsers.
- **Tasks Not Executing**: Check if the tasks are properly enqueued and that the watcher is correctly monitoring the page state.

# See Also

- [ListQueue](./ListQueue) - Parent class
- [FrameQueue](./FrameQueue) - Animation frame queue commonly used together
- [IdleQueue](./IdleQueue) - Browser idle queue
