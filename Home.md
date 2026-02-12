# time-queues [![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/time-queues.svg
[npm-url]: https://npmjs.org/package/time-queues

Welcome to the `time-queues` wiki! This documentation provides comprehensive information about the `time-queues` library.

## Overview

`time-queues` is an efficient, lightweight library for organizing asynchronous multitasking and scheduled tasks in JavaScript applications. It works seamlessly in browsers and server-side environments like Node.js, Deno, and Bun.

The library provides elegant solutions for common timing and scheduling challenges, helping developers create responsive, efficient applications that follow best practices for resource management and user experience. It offers flexible queue implementations with concurrency control, browser performance optimization, and utility functions for common async patterns.

## Key Features

- **Efficient Task Scheduling**: Schedule tasks to run at specific times or after delays
- **Browser Performance Optimization**: Execute tasks during idle periods or animation frames
- **Page Lifecycle Management**: Respond intelligently to page visibility and focus changes
- **Resource Management**: Control execution rates with throttling and debouncing
- **Minimal Dependencies**: Relies only on [list-toolkit](https://www.npmjs.com/package/list-toolkit), a zero-dependency library

## Documentation

This wiki contains detailed documentation for all components of the `time-queues` library:

### Core Task Queue Classes

- [MicroTask](./MicroTask): Base class for deferred execution
- [MicroTaskQueue](./MicroTaskQueue): Base class for task queues
- [ListQueue](./ListQueue): List-based queue implementation

### Concurrency Control

- [LimitedQueue](./LimitedQueue): Queue with controlled concurrency
- [Throttler](./Throttler): Control execution rate based on keys
- [Counter](./Counter): Track pending task counts

### Browser-Specific Components

- [IdleQueue](./IdleQueue): Execute tasks during browser idle periods
- [FrameQueue](./FrameQueue): Execute tasks during animation frames
- [PageWatcher](./PageWatcher): Monitor and respond to page lifecycle changes

### Scheduling & Timing

- [Scheduler](./Scheduler): Time-based task scheduling
- [Retainer](./Retainer): Resource lifecycle management

### Utility Functions

- [defer()](<./defer()>): Execute tasks in the next tick
- [sleep()](<./sleep()>): Promise-based delay function
- [throttle()](<./throttle()>): Limit function execution rate
- [debounce()](<./debounce()>): Delay function execution until input stabilizes
- [sample()](<./sample()>): Execute function at regular intervals
- [audit()](<./audit()>): Execute function after specified delay
- [batch()](<./batch()>): Execute async operations with controlled concurrency

### Random Distribution Utilities

- [random-dist](./random-dist): Generate random numbers from various probability distributions
- [random-sleep](./random-sleep): Create randomized delays with various probability distributions

## Getting Started

To get started with `time-queues`, install it via npm:

```sh
npm install time-queues
```

Then import the components you need in your project:

```js
// Import specific components
import {Scheduler, repeat} from 'time-queues/Scheduler.js';
import idleQueue from 'time-queues/IdleQueue.js';
import defer from 'time-queues/defer.js';

// Use the components in your application
```

For more information, see the documentation for each component in this wiki.

## Browser-related notes

Internally it uses `list-toolkit` and leverages the following browser APIs:

- [requestIdleCallback()](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback)
- [requestAnimationFrame()](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)
- [queueMicrotask()](https://developer.mozilla.org/en-US/docs/Web/API/queueMicrotask)
- [setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setTimeout)
- Various events and properties.

There are many articles on the subject that detail how to leverage the APIs writing efficient applications.
Some of them are:

- [Background Tasks API](https://developer.mozilla.org/en-US/docs/Web/API/Background_Tasks_API)
- [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)

This package eliminates the need to write code that you'll write anyway following best practices.

### Running a test web application

Don't forget to look at a test web application that uses the library. For that you should start a server:

```sh
npm start
```

And navigate to [http://localhost:3000/tests/web/](http://localhost:3000/tests/web/) &mdash;
don't forget to open the console and play around: switch tabs, make other window active,
navigate away and come back, and so on.
See how queues work in [tests/web/test.js](https://github.com/uhop/time-queues/blob/main/tests/web/test.js).
