# time-queues [![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/time-queues.svg
[npm-url]: https://npmjs.org/package/time-queues

Lightweight library for asynchronous task scheduling and concurrency control in JavaScript. Works in browsers, Node.js, Deno, and Bun.

For installation, quick start, and browser notes see the [README](https://github.com/uhop/time-queues/blob/master/README.md). For copy-pasteable examples see [examples](https://github.com/uhop/time-queues/blob/master/examples/README.md).

## Component Reference

### Queues

- [Scheduler](./Scheduler) &mdash; time-based task scheduling (delays, dates, repeats)
- [IdleQueue](./IdleQueue) &mdash; run tasks during browser idle periods
- [FrameQueue](./FrameQueue) &mdash; run tasks in animation frames
- [LimitedQueue](./LimitedQueue) &mdash; concurrency-controlled async queue
- [PageWatcher](./PageWatcher) &mdash; react to page lifecycle changes

### Utility Functions

- [sleep()](<./sleep()>) &mdash; promise-based delay
- [defer()](<./defer()>) &mdash; execute on next tick
- [throttle()](<./throttle()>) &mdash; rate-limit a function (first call wins)
- [debounce()](<./debounce()>) &mdash; delay until input stabilizes
- [sample()](<./sample()>) &mdash; sample at regular intervals
- [audit()](<./audit()>) &mdash; collect then execute after delay
- [batch()](<./batch()>) &mdash; run async ops with concurrency limit

### Supporting Classes

- [Throttler](./Throttler) &mdash; key-based rate limiting
- [Retainer](./Retainer) &mdash; resource lifecycle management
- [Counter](./Counter) &mdash; track pending task counts
- [CancelTaskError](./CancelTaskError) &mdash; cancellation error class

### Base Classes

- [MicroTask](./MicroTask) &mdash; base task unit
- [MicroTaskQueue](./MicroTaskQueue) &mdash; abstract queue base class
- [ListQueue](./ListQueue) &mdash; linked-list queue implementation

### Random Utilities

- [random-dist](./random-dist) &mdash; random numbers (uniform, normal, exponential, Pareto)
- [random-sleep](./random-sleep) &mdash; randomized delays from various distributions

### Page Load Helpers

- [whenDomLoaded()](<./whenDomLoaded()>) &mdash; run code when DOM is ready
- [whenLoaded()](<./whenLoaded()>) &mdash; run code when page is fully loaded

## For Contributors & AI Agents

- [AGENTS.md](https://github.com/uhop/time-queues/blob/master/AGENTS.md) &mdash; project conventions for contributors and AI coding assistants
- [llms.txt](https://github.com/uhop/time-queues/blob/master/llms.txt) &mdash; machine-readable project summary
- [llms-full.txt](https://github.com/uhop/time-queues/blob/master/llms-full.txt) &mdash; full API reference for LLMs
